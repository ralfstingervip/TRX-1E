# DSP guide

Unofficial community notes. Not affiliated with or endorsed by Whistler.

This page explains what the DSP in the TRX-1 / TRX-1E does, the C55x basics you need before you touch it, and how new receive modes were added as small add-ons next to the stock decoders. Read [hardware-overview.md](hardware-overview.md) first.

The vendor firmware files are protected. This guide does not cover unwrapping them, and you must work only with firmware you are legally entitled to analyse in your jurisdiction.

## 1. What the DSP does

| Area | Work |
| --- | --- |
| Sampling | Takes discriminator audio from the codec through DMA in ping-pong blocks. Each block is 20 ms of audio. Block length and sample rate depend on the mode |
| Analog | Passes FM / AM audio through and handles tone squelch detection |
| Digital front ends | Symbol clock recovery and slicing for the four-level FSK modes (P25 Phase 1, DMR, NXDN and others), plus the two-level FSK control channels of the older trunking systems |
| Sync and framing | A small "sync pattern registry": each mode registers the sync patterns it wants, and a shared search routine matches them on the symbol stream |
| Decoders | Frame decoding and FEC for each supported protocol. Decoded control words go to the CPU |
| Vocoder | A vendor-licensed library that decodes both IMBE (full rate) and AMBE+2 (half rate) voice frames to audio |
| Audio out | Decoded audio is queued in a small ring of slots. The codec interrupt drains one slot at a time. It mutes on underrun |
| Recording tap | An optional path that resamples audio to 8 kHz and streams it to the CPU for recording to the SD card |
| Host link | Parses CPU commands and builds replies (see [hardware-overview.md](hardware-overview.md)) |

The DSP program runs a main loop. On each new audio block, that loop calls a **pre-processing slot** and then a **processing slot**. These slots are function pointers that the current mode installs when it is tuned. This design is what made clean add-ons possible: a new mode installs its own routines in those slots and leaves the stock ones untouched.

## 2. C55x basics for modders

You need these facts from TI's public documentation before any of the rest makes sense. The CPU reference guide is SPRU371, the instruction set guides are SPRU374 (mnemonic) and SPRU375 (algebraic), the bootloader note is SPRA375, and the C5507 datasheet is SPRS244. All are on ti.com.

### Memory model

- **Unified map.** Program and data share one address space in on-chip RAM. The C5507 has 64K 16-bit words of RAM: a dual-access block and a single-access block. Code can run from either. There is also a ROM that holds the bootloader.
- **Two kinds of address.** Program addresses count **bytes**. Data addresses count **16-bit words**. Data word *W* is the same memory as program bytes *2W* and *2W+1*, high byte first. Most early confusion comes from mixing the two. Always write down which kind of address you mean.
- **Variable-length instructions.** Instructions are 1 to 6 bytes long and need not be aligned. You cannot find instruction boundaries by counting. Always work from a real disassembler.
- **Parallel pairs.** Two instructions can be joined into one parallel pair, and some conditional-execute forms attach to the instruction before or after them. If you overwrite a few bytes that the CPU reads as half of a pair, the meaning of the *next* stock instruction can change. This happened in practice: a 3-byte hook paired with the following stock instruction, and the branch landed 2 bytes off. The fix was to replace the whole pair with a full-width jump plus a no-op. Lesson: after every patch, disassemble the patched bytes **together with** their stock neighbours.
- **Status-bit modes.** Several status bits change how the same bytes decode or behave: the addressing mode, the compiler mode and C54x compatibility. Your assembler must be told the same mode bits the stock code was built with. Otherwise it encodes different bytes for the same text.
- **Stacks.** There is a data stack and a system stack. In the 32-bit stack mode they move together. Stock routines expect a particular stack alignment. One lesson: the vocoder library reads words relative to the stack. Calling it at the wrong stack parity crashed it in emulation, so call it at the same depth and parity as the stock caller.
- **Calling convention.** The TI C compiler passes the first arguments in accumulators and auxiliary/temporary registers and returns results in a fixed register. Hand-written stock code mostly follows this. Check which registers each stock routine preserves before you rely on them surviving a call.

### Boot-table / section idea

The DSP image is a TI boot table (see [hardware-overview.md](hardware-overview.md)): an entry point, a few register settings, then a list of `(byte count, load address, data)` sections, then a zero terminator. Practical consequences:

- To **add new code**, you can append a new section with its own load address before the terminator. The stock sections stay byte-identical.
- To **reuse dead stock code**, you change bytes inside an existing section. The table length does not change.
- The ROM bootloader keeps its own state in the lowest part of RAM, so sections must not load there (see SPRA375).
- The table has no checksum or section count. The CPU only checks that each section fits inside the file.
- Write a small tool that walks the table, refuses overlaps, odd lengths and out-of-range addresses, and re-walks its own output. A "diff check" that proves only the intended bytes and sections changed is the single most useful safety tool on the DSP side.

### Cycle budget

- The DSP clock comes from a crystal times a PLL multiplier set in the boot table's register list. The crystal frequency is not known. Datasheet limits put the core clock somewhere between roughly 27 and 110 MHz **(unverified)**.
- Measured in emulation with a simple cycle model (one cycle per instruction, published costs for branches and calls, no memory stalls, so this is a floor):

| Work | Cost per call | Rate | Load |
| --- | --- | --- | --- |
| One IMBE (full-rate) vocoder frame | about 120 k cycles | 50 per second | about 6 M cycles/s |
| One AMBE+2 (half-rate) vocoder frame | about 94 k cycles | 50 per second | about 4.7 M cycles/s |

- The YSF wide-voice mode (VW) makes the same vocoder calls at the same rate as stock P25 Phase 1. So if P25 voice works on your radio, VW voice fits too.
- Avoid bursts. Two vocoder frames in one processing pass cost about 245 k cycles at once. Spread work evenly over the 20 ms blocks.

## 3. The add-on ("shim") approach

The project's rule was **add, never rewrite**. Stock decoders stay byte-for-byte the same. A new mode runs only when the CPU asks for it.

### What a shim looks like

A shim is a small block of new DSP code, a few hundred bytes. It hooks in at two places:

1. **Mode-dispatch gate.** The stock "set channel" handler decides what to do with the mode byte. One short stock instruction sequence there is replaced by a jump to the gate. For every stock mode value, the gate restores exactly the register state the stock code would have had and jumps back. For the new mode value only, it:
   - calls the stock front-end initialiser for the P25 C4FM case (same sample rate, same symbol clock),
   - resets the sync registry, then registers the new protocol's sync pattern (and an inverted copy, because the RF polarity is not known in advance),
   - installs the shim's own processing routine in the processing slot.
2. **Command-dispatch guard.** The stock command parser has a bounds check. Commands above the stock range normally get a filler reply. A guard is placed on that path. It handles the new command number(s) and runs the displaced stock instructions verbatim for everything else.

The shim's processing routine then runs once per audio block. It:

- calls the stock C4FM symbol-clock routine on the block, exactly as the P25 handler does,
- calls the stock sync search and level-fit routines,
- calls the stock slicer to turn soft symbols into dibits,
- packs the dibits into a small ring buffer in otherwise unused RAM.

The CPU drains the ring with the new query command. Each reply carries a count and a run of packed dibits.

### Why split the work between DSP and CPU

A full YSF decoder (FICH Golay and CRC, Viterbi, de-interleaving, DCH, voice extraction) needs a few KB of code. The DSP image has nowhere near that much free space (see section 6). So the design was split:

- the **DSP** does what only the DSP can do: demodulate and slice symbols, and run the vocoder;
- the **CPU** runs the protocol core in C on the dibit stream (see [cpu-firmware-guide.md](cpu-firmware-guide.md)).

Voice frames found by the CPU core go back to the DSP in the same kind of command and are handed to the stock vocoder.

The same split was used for the other add-ons:

| Feature | DSP side | CPU side |
| --- | --- | --- |
| YSF (C4FM, 4800 sym/s) | Stock C4FM front end, slicer, dibit ring; vocoder calls for voice | Frame sync, FICH, data channel, voice frame extraction |
| APRS (Bell 202 AFSK, 1200 baud) | New small AFSK demodulator (tone correlator, bit clock, NRZI) on the FM audio block | HDLC flag hunt, bit de-stuffing, CRC, AX.25 and APRS parsing |
| FLEX (1600 / 3200 bps) | Four-level symbol stream at a fixed 3200 sym/s; the CPU decimates for the 1600 sym/s parts | Sync, frame info word, BCH, page assembly |

Each add-on gets its **own** mode value and its **own** query command. If a query reaches a DSP image that lacks that add-on, it gets the stock filler reply, which can never be mistaken for data. The CPU can then show "no DSP image" instead of decoding garbage.

### Reusing the stock C4FM front end

YSF and P25 Phase 1 both use four-level C4FM at 4800 symbols per second, so the stock P25 front end could be reused unchanged. Analysis of that front end found:

- Samples arrive at about 19.2 kHz, which is **4 samples per symbol**. The stock symbol clock is a simple resonator with zero-crossing interpolation. It only works at that ratio: at 2 or 5 samples per symbol it failed in emulation.
- There is **no digital filter** between the codec and the symbol clock in any stock digital mode. All filtering is analog or inside the codec.
- On a recorded YSF capture run through the emulated stock front end, adding a plain 4-sample moving average before the symbol clock raised good-header decodes from about 48 to 57 out of 57. That is a few dozen bytes of code and the best result of the filters tried.
- The slicer levels are fitted by the stock routine after each sync hit. Set the stock "snap on next fit" flag before every search, the same way the stock modes do. Otherwise later fits drift slowly from stale values.

### Leaving the new mode safely

When the user goes back to a stock mode, every bit of DSP state the shim touched must be rebuilt by the stock mode's own setup. A full review found that every stock mode that goes through the normal front-end setup resets:

- the processing slot,
- the sync registry,
- the level-fit flags,
- the symbol-clock state.

So no stock mode reads a value the shim left behind. A few stock "follow-up" mode values skip the full setup by design. They behave the same after any previous mode, so the shim adds no new exposure there. Do this review for every new mode you add.

## 4. Vocoder notes (general)

- The radio's DSP firmware contains one vocoder library. It decodes both **IMBE** (the P25 Phase 1 full-rate vocoder, 144-bit FEC-coded frames) and **AMBE+2** (the half-rate vocoder used by DMR, P25 Phase 2 and YSF DN mode, 72-bit coded frames).
- The library is vendor-licensed code. These notes only describe how stock code calls it: a pointer to a frame of soft-bit words, a rate flag, and a "bad frame / mute" flag. It picks the frame length from the rate and switches rate lazily when the flag changes. Do not copy or redistribute any part of it.
- **YSF DN** voice carries the 49 AMBE+2 voice bits in a YSF-specific layout. They have to be re-encoded into the 72-bit DMR air layout the library expects. Open-source references (MMDVM, MMDVM_CM, DSDcc) show the bit mappings.
- **YSF VW** (voice full rate) carries IMBE frames that can be fed in the same form P25 Phase 1 uses.
- Decoded audio goes into the audio ring. If the ring is full, the block is dropped. A lost frame plays as silence.
- In emulation, the library's FEC stage was proven to recover the exact voice bits, including one corrected bit error. The emulated PCM output was not trustworthy (a large DC offset), so audio quality could only be judged on the radio.

## 5. Testing offline with emulation

Nothing went to the radio before it passed offline tests. The DSP side used a small **C55x interpreter written in Python**:

- **Decoder from disassembly text.** Instead of decoding binary, the interpreter reads the disassembler's listing (address, bytes, mnemonic, operands) and runs it. Patched byte ranges are re-disassembled with TI's own disassembler and spliced in.
- **High-level hooks.** The floating-point helper library uses hundreds of instruction forms. These routines can be run as Python functions (add, multiply, convert, divide). One bug in the emulated float code once made a working shim look broken, so cross-check suspicious results with the hooks on and off.
- **Machine model.** It models 16-bit data words, accumulators, auxiliary and temporary registers, both stacks, block repeats and parallel pairs. It does not model interrupts, DMA, peripherals or cycle-exact timing. Any unknown instruction raises an error instead of being skipped silently.
- **Differential tests.** Run the stock and patched images from the same state, with the same registers, for every mode value and every command number, and compare all registers and the stack. Only the new mode and the new commands may differ.
- **End-to-end signal tests.** Synthesise a test signal (a C4FM frame through a root-raised-cosine filter at 4 samples per symbol, or an AFSK packet resampled to the DSP rate). Feed it through the real stock front end and the shim, then decode the output with the host reference decoder. Real off-air captures from public sources make the best tests.
- **Mutation checks.** Deliberately break one constant in the patch (a mask, a repeat count, a shift). The test must fail. If it still passes, the test is not testing anything.

Limits found the hard way:

- The emulator stubbed the stock mode-switch routine, interrupts and DMA. It reported success on paths that froze on the real radio, because of DSP sleep state and a missing tune command (see [lessons-learned.md](lessons-learned.md)).
- Disassemblers can mis-render paired conditional instructions. When the two tools disagree, trust TI's own disassembler over a general-purpose one.

## 6. Space and headroom

The stock DSP image is nearly full. Measured headroom in one image revision:

| Kind of space | Size (approx.) | How it was found | Risk |
| --- | --- | --- | --- |
| A RAM gap that no boot section loads | a few hundred bytes | Section map | Low. Needs a new boot section |
| Unreferenced ("orphan") stock functions | about 2.8 KB in total, largest single run under 700 B | Cross-reference scan plus rules: no direct refs, no 24-bit pointer copies, no split immediate pointer forms, preceded by a return or jump, closed transitively | Medium. A computed pointer could still reach them |
| Unused RAM words for state | a few hundred bytes | No absolute references, not loaded by any section | Medium. Stock use through a pointer is unknown |
| Oversized stacks | up to about 1.8 KB | Static stack-depth bound | Needs an on-device high-water test first |
| Code of a stock feature the owner chose to give up | about 1.3 KB (one trunking decoder) | Close its entry, then prove nothing else reaches it | Removes a stock feature |

Rules that worked:

- **Canary before code.** Before you put live code into an orphan region, ship a test image that writes an ID word into a free RAM location whenever any orphan entry runs, then returns. Run every stock mode and read the word back. If it is non-zero, that region is not dead.
- **Paint test before trusting free RAM.** Fill the candidate RAM with a pattern, run every mode, and read it back.
- **Mask every ring index** right before each store. Then a corrupted index can never write outside the ring.
- **Size the rings for the slowest consumer.** A 128-dibit ring overflowed whenever one CPU loop pass took longer than about 16 ms, and the result was robotic, broken voice. Enlarging it to 512 dibits, with an overrun counter in the reply, was the fix. Put the counter in from the start.
- Compile each new function into its own section, so the linker can spread code across several small holes.

## 7. DSP build flow (concept)

1. Write the shim in C55x assembly, algebraic syntax (or C for larger pieces such as the AFSK demodulator).
2. Build it with the TI C5500 Code Generation Tools. Set the target device and the same status-bit modes as the stock code.
3. **Toolchain gate:** disassemble a range of stock code with the TI disassembler, reassemble it with the TI assembler, and require a byte-identical result. This proves your syntax and mode settings match the stock encoding.
4. Link at the chosen address. Extract the bytes and the hook-site bytes.
5. Insert them into the boot table with an injector that refuses anything outside the allowed ranges.
6. Run the diff check (only the listed stock bytes and new sections changed), then the emulator tests.
7. Turn the result into a card file the radio accepts (not covered here), and put it on a **copy** of the SD card contents. The original card file must be backed up with a hash.

See [software-and-tools.md](software-and-tools.md) for the tools and [modding-workflow.md](modding-workflow.md) for the device steps.
