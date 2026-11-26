# CPU firmware guide

Unofficial community notes. Not affiliated with or endorsed by Whistler.

This page covers the main CPU (Renesas M16C/62P family): how its firmware is organised, how add-on features were hooked in without changing stock behaviour, how tight the space is, and how a patched image is built in concept. Read [hardware-overview.md](hardware-overview.md) first. The DSP side is in [dsp-guide.md](dsp-guide.md).

The vendor firmware files are protected. This guide does not cover unwrapping them, and you must work only with firmware you are legally entitled to analyse in your jurisdiction.

## 1. What the CPU firmware does

| Area | What it covers |
| --- | --- |
| Start-up | Clock and port setup, RAM initialisation, heap set-up, DSP reset and DSP image streaming from the SD card |
| UI | Keypad scanning, the character LCD, a menu engine driven by ROM tables, editors for channels, systems and settings |
| Database | Channel, system and scan-list records stored as files on the SD card |
| Scan and search | The main scan loop, band search, the frequency library |
| Trunking | Control-channel state machines for the supported trunking systems. These read decoded control words from the DSP |
| Mode control | Building the tune request for each channel and sending the set-channel command (with its mode byte) to the DSP |
| Audio decisions | Squelch, mute and unmute, volume, digital-voice gain, recording and playback |
| PC link | A serial protocol over the USB bridge, used by the vendor PC software |

The firmware is written mostly in C, built with the Renesas toolchain for the M16C. It uses a small fixed-block heap allocator and a cooperative main loop. There is no RTOS.

## 2. Menus

- Menus are data, not code. Each menu is a ROM table of fixed-size item records. A record holds a pointer to the item name, an item type (list choice, number, sub-menu and so on), an ID, the offset of the variable it edits inside the current record, a size, a maximum value, and a pointer to its option strings.
- A generic menu engine draws the rows, handles the keys and calls per-item get / apply routines.
- That gives you two cheap ways to add UI:
  1. **Extend an existing list item.** Point the item at a new, longer option list and raise its maximum. Then hook the item's get and apply routines so the new option is handled by your code and every other value goes to the stock code. The first YSF prototype did this: it added a "YSF" choice to a channel's receive-mode list.
  2. **Add new Main Menu rows**, each with its own small sub-menu, built from the stock widget routines and a new ROM row table. The final design used this. YSF, APRS and FLEX each became a Main Menu entry with Receive, Frequency and feature-specific settings (for example the YSF DG-ID filter and APRS output over USB). It was simpler for the user and kept the add-on away from the scan loop.
- When you hook an item, identify it by a byte pattern that occurs only once in its record, not by its position. Check which registers are still live at the point where you jump back into stock code.

## 3. Modes and the mode byte

- A channel record does **not** store the DSP mode byte. The mode byte is computed at run time from the record's receive-mode field, a few flag bits (digital type, slot and so on) and, for trunking, the state machine.
- The resulting mode byte goes into the set-channel command (see [hardware-overview.md](hardware-overview.md)).
- To add a mode:
  - **Pick a mode value the stock CPU can never send.** Check every place that builds the mode byte, and prove that none of them can produce your value, including from bounded variables, not only constants.
  - **Never store the new value in a record** that stock firmware might read after a revert. The YSF prototype stored "this channel is YSF" as a spare flag bit that stock code ignores. It then checked, in the code and in the emulator, that stock firmware treats such a record as plain FM. Also check how the vendor PC software treats that bit; that was never settled.
  - The DSP side needs a matching gate for the same value (see [dsp-guide.md](dsp-guide.md)).

## 4. The scan loop and why "tune" matters

The stock flow for a conventional channel, in outline:

1. The scan loop steps through the active scan lists.
2. For each channel it loads a tune object from the record (frequency, receive mode, flags).
3. The tune routine programs the PLL and sends the set-channel command.
4. The loop polls the DSP status for carrier and sync, and decides whether to stop, unmute, record or move on.
5. Trunking modes run a per-system state machine on top of this, fed by DSP query results.

Lessons from the add-on screens:

- **The Main Menu parks the RF section and puts the DSP to sleep.** A new receive screen launched from the Main Menu must do what the stock screens do:
  - wake the DSP on entry and send it back to sleep on exit,
  - **resume the RF section**, otherwise no tune happens and the DSP never gets a set-channel command.

  Both mistakes were made, and both looked like "the DSP is broken".
- **Use the same tune options as the stock digital modes.** An "analog only" tune option meant stock code never sent the new mode byte.
- **Call the stock "digital voice active" routine** when your mode plays decoded voice. Stock digital modes do this to apply a volume boost. Without it, the voice was very quiet.
- **Poll often enough.** The CPU has to drain the DSP's ring buffer before it overflows (see [dsp-guide.md](dsp-guide.md)). Measure your worst main-loop pass, not the average.

## 5. How add-ons hook in, additively

The core rules:

- New features get **new code**. Existing code may be **called** or **copied**, but not changed.
- An existing code path may only be diverted by a branch that is taken for the new mode, item or command alone. Every other case must run the original instructions.
- Every patched byte goes on a written **allow-list**, with its old value and a one-line reason why existing modes are unaffected.
- Never patch the boot area or the fixed vectors. Never call flash erase or write routines. Never touch the registers for power, charging, clocks / PLL, the watchdog, port directions or LCD bias. If you need one of those, call the stock routine the way stock code does.
- Fail safe: on lost sync, a bad frame or a DSP timeout, fall back to idle or scan. Never hang. Never call the firmware's fatal-error path.

The hook mechanics on the M16C:

1. At a hook site, replace one or two stock instructions (at least 4 bytes) with a far jump or far call to new code. Pad with no-ops if needed.
2. The new code first checks whether this is "its" case (its menu item, its mode value).
3. If not, it re-executes the displaced ("stolen") instructions and jumps back just after the hook.
4. If yes, it does the new work and returns the way the stock routine would.
5. Preserve every register the stock code reads after the jump-back. Check this against the disassembly, not just the decompiled C.

### Where new code can go

| Option | Notes |
| --- | --- |
| **Grow the image** past its stock end, inside the same flash block | Simplest: all new code sits in one place, and stock bytes change only at the hook sites. Stay well inside the area the vendor updater rewrites. Never let the image reach the boot area |
| **Dead stock routines** | Routines with no references found anywhere (no calls, no pointer copies, no jump-table entries). They are small and scattered. Each needs its own trampoline. A computed pointer can never be ruled out completely |
| **Code of closed stock features** | On the TRX-1E there was not enough room. With the owner's agreement, five rarely used stock features were closed (location search, an online database import, weather alerts with their alert mode, and one trunking system). Closing means stubbing each entry point so stock code can never reach the rest. A separate free-map tool then proves which bytes became unreachable. This freed about 50 KB |

### RAM and heap

- RAM is small (tens of KB). It holds initialised data and BSS, a heap of about 20 KB, a user stack of about 2 KB and a small interrupt stack.
- Static gaps in the variable map are usually not free. Something reaches them through a pointer.
- Safest choice: **allocate your state from the stock heap on entry to your screen and free it on exit**, the same pattern the stock screens use.
- **Heap exhaustion halts the radio** with an error screen until power-off. Always check the largest free block before you allocate. The stock peak heap use depends on user data (how many scan lists are marked and so on), so it cannot be proven safe statically.
- Shrinking the heap to carve out static RAM was considered and rejected as a first choice, because it lowers a ceiling every stock mode depends on.
- Stack depth: keep new code shallow. The stock stack headroom was never measured on the device.

## 6. CPU load of protocol cores

The CPU is slow compared with the DSP. A core-clock figure of about 24 MHz was assumed throughout **(unverified)**. Load was measured, not guessed:

- The protocol core was compiled with the real M16C compiler and run in an emulator, which counted instructions per frame.
- A cycle model built from the published M16C software manual turned the counts into cycles. It came out at about 2.9 cycles per instruction, with a full prefetch queue and no wait states, so it is optimistic.
- Every result was checked bit-exact against a host build of the same C source and against a Python reference decoder.

| Core | Load (of a 24 MHz CPU) | Notes |
| --- | --- | --- |
| YSF receive core, first straightforward C | about 40 % | The Viterbi decoder alone was half of it |
| YSF receive core, optimised | about 10 % mean, 12.5 % worst 100 ms frame | Fewer metric calls, near data instead of far ROM reads, a cheaper sync test. Idle hunting costs about 5 % |
| YSF extra data channel (second half) | did not fit the budget | Left out |
| APRS full core on the CPU (demodulator included) | 76 % to over 100 % | Not workable, so the demodulator moved to the DSP |
| APRS framing only (HDLC, CRC, AX.25 / APRS parse) | about 2 to 3 % | Runs on the CPU |
| FLEX decode core (on a DSP symbol stream) | about 5.5 % mean, 8.4 % worst frame | Runs on the CPU |

Budget rule that worked: the worst frame at the nominal clock must stay at or under 25 % of the CPU. It must also stay there when you assume a slower clock **or** more cycles per instruction (one at a time). Also look at the **worst single symbol** (for example a Golay decode of a bad codeword). It has to finish before the DSP ring fills, so size the ring with slack.

Tips:

- Compile with size optimisation and look at the generated assembly. On the M16C, `const` tables can end up as slow far reads. Copying hot tables to near RAM, or changing their placement, made a large difference.
- Watch out for library helpers. 32-bit divide and multiply call runtime routines, and they are expensive.

## 7. Patch build pipeline (concept)

```text
 your source (.a30 / .c)
        |  Renesas assembler / compiler (listing gives exact bytes)
        v
 new code bytes + hook bytes
        |  apply to a copy of the stock plain image
        v
 patched plain image ---> diff check against the allow-list (no other byte may differ)
        |
        |  recompute the whole-image CRC
        v
 checked plain image ---> emulator regression (stock-path jobs must match stock exactly)
        |               ---> independent audit (a second person or a second agent)
        |  vendor packaging layers (not covered here)
        v
 upload file  --->  device step (only with explicit approval; rollback written down)
```

Key points:

- **Layers.** The image the radio runs is a plain binary. The vendor's update file adds protection layers on top. Those layers are out of scope here. Everything in this guide works on the plain image you are entitled to analyse.
- **Checksum.** The plain image carries a 16-bit CRC (a standard CCITT / XMODEM-style CRC) over the rest of the image. After any change it must be recomputed, or the boot loader will reject the image. No other checksum covering program flash was found in the application.
- **Do not touch** the area of the image that holds the firmware for the USB bridge chip. The application compares against it and can reflash that chip.
- **Reproducible builds.** Each build script should pin the hash of its inputs and of its output. It should rebuild identically, and it should have negative controls: a stray byte, a second caller of a stub, or a jump into a no-touch routine must each make it fail.
- **Length.** If you grow the image, the vendor boot loader must accept the new length. Test that first with a "no-op" growth image (a few extra bytes reachable from one harmless screen) before you ship real features.

### Emulator regression

The CPU side used Ghidra's p-code emulator driven by a small Python runner:

- Load the plain image. Run individual routines with seeded registers and RAM. Stop at a sentinel return address.
- **Count every hardware-register access** made by new code, so you can show it touches no hardware.
- Run a large set of stock-path jobs on both the stock and the patched image. Require identical results. The project ended with about 1,600 such jobs.
- Ghidra's M16C processor description had several semantic bugs: carry after compare and subtract, subtract-with-borrow, push-multiple, sign-extend, a few flag cases, and division. These caused false crashes and wrong results. They were fixed with hooks in a local copy. Test the emulator itself with known-answer cases before you trust it.
- The emulator's write log once missed every store to a fixed address. Do not rely on a single tool for "writes only where allowed". Back it with a static audit.

## 8. Porting between TRX-1 and TRX-1E

The two models run different CPU firmware branches (see [hardware-overview.md](hardware-overview.md)). A patch written for one does not apply to the other as-is:

- Build a function map between the two images (by code similarity). Re-derive every hook site, call target, ROM table and RAM variable through it.
- Verify the bytes at each mapped site (the stolen bytes must match). Mark anything that does not map cleanly as "needs design".
- Re-derive the no-touch list (boot, flash, clock and power routines) for the new image.
- Re-check free space from scratch. The TRX-1E had far less room after its image end than the TRX-1.

See [modding-workflow.md](modding-workflow.md) for the step-by-step device process, and [safety-and-recovery.md](safety-and-recovery.md) before any CPU flash.
