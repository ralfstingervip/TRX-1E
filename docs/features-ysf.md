# Adding Yaesu System Fusion (C4FM) receive

> Unofficial community notes. Not affiliated with or endorsed by Whistler.

This page describes how a YSF receive mode can be added to a TRX-1 / TRX-1E as a new, separate mode. It covers the
protocol, the architecture that was chosen, the voice path, the offline test method and the status. It does not contain
vendor code, addresses or command values. For the hardware and the two firmware halves, read
[hardware-overview.md](hardware-overview.md), [dsp-guide.md](dsp-guide.md) and
[cpu-firmware-guide.md](cpu-firmware-guide.md). Before you touch a radio, read
[safety-and-recovery.md](safety-and-recovery.md).

## 1. Protocol basics (from public sources)

YSF is Yaesu's digital amateur mode. Yaesu published a description called "Amateur Radio Digital Standards". Open-source
implementations such as MMDVMHost (<https://github.com/g4klx/MMDVMHost>) and the MMDVM modem firmware
(<https://github.com/g4klx/MMDVM>) confirm the details. Read them; do not paste their GPL code into your project.

### 1.1 Modulation

| Item | Value |
| --- | --- |
| Modulation | C4FM (4-level FSK), the same family as P25 Phase 1 |
| Symbol rate | 4800 symbols/s, 2 bits per symbol, so 9600 bit/s |
| Levels | Four deviation levels, about +/-900 Hz and +/-2700 Hz. That is about 1.5 times the P25 deviation |
| Filter | Raised-cosine family, roll-off 0.2 |
| Bandwidth | About 12.5 kHz channel |

Because the deviation is larger than P25, a slicer tuned for P25 levels loses margin on YSF. Keep this in mind if you
reuse an existing P25 front end.

### 1.2 Frame structure

| Part | Size | Purpose |
| --- | --- | --- |
| Frame sync (FS) | 40 bits (20 symbols) | A fixed pattern that marks the start of each frame. It uses all four levels |
| FICH | 200 bits on air | Frame Information Channel: says what kind of frame this is and how to read the payload |
| Payload | 720 bits | Voice and/or data, layout depends on the data type |
| Total | 960 bits = 480 symbols = 100 ms | No status symbols are inserted, unlike P25 |

A transmission starts with one or more header frames, then communication frames, then a terminator frame.

### 1.3 The FICH

The FICH carries 32 information bits. On air they are heavily coded for error correction:

1. A 16-bit CRC is added.
2. The 48 bits are split into four words and each is coded with an extended Golay(24,12) code.
3. A rate-1/2, constraint-length-5 convolutional code is applied.
4. The 200 coded bits are interleaved.

Decoding reverses this: de-interleave, Viterbi decode, Golay correct, then check the CRC. The fields include the frame
type (header, communication, terminator), the call mode, block and frame counters, and the **data type (DT)**.

Useful fact: the same convolutional code is used by NXDN, and the same Golay code by DMR voice. A radio that decodes NXDN
and DMR already has the maths, even if you cannot call it directly.

### 1.4 The four data types

| DT | Name | Voice | Notes |
| --- | --- | --- | --- |
| V/D type 1 | "V1" | AMBE+2 half rate, in the DMR 72-bit on-air form | Rare in practice |
| Data FR | Data full rate | none | Data only |
| V/D type 2 | **DN** | AMBE+2 half rate, 49 bits per 20 ms | The most common mode. Voice and a small data channel share each frame |
| Voice FR | **VW** | Full-rate 144-bit codewords | Higher audio quality. The spec calls it "Enhanced Full-Rate"; MMDVMHost treats the frames as bit-identical to P25 Phase 1 IMBE codewords |

**DN** voice is coded with interleaving, data whitening (a fixed pseudo-random sequence from the spec) and a simple
3-times repetition of the most important bits. There is no Golay code on DN voice.

**VW** voice uses the same codeword layout as P25 Phase 1 voice, so a P25 IMBE decoder can play it (Inferred from
MMDVMHost; confirm on your own captures).

### 1.5 Callsigns

Header and terminator frames carry source, destination and repeater callsigns in a data channel with its own CRC and
convolutional code. In DN mode the callsigns are also spread over communication frames, one field per frame number. A
receiver that joins mid-call can show the source callsign within about a second.

## 2. Architecture chosen: DSP streams symbols, CPU runs the protocol

The radio has two processors (see [hardware-overview.md](hardware-overview.md)):

- A **DSP** that does demodulation, FEC and the voice codec. Its firmware is loaded from the SD card at every power-up.
- A **CPU** that runs the user interface, scanning and the control logic. Its firmware lives in flash.

### 2.1 Options considered

| Option | What runs where | Problem |
| --- | --- | --- |
| All on the DSP | Sync, FICH, voice extraction all inside the DSP | The YSF core is a few kilobytes of code. Proven-free DSP space was only a few hundred bytes. Making room meant shrinking memory used by every stock mode |
| All on the CPU | CPU samples audio and demodulates | CPU too slow for 4800 sym/s demod, and the audio path is not suitable |
| **Split (chosen)** | DSP: stock C4FM front end, then stream raw symbols to the CPU. CPU: sync search, FICH, callsigns, voice extraction. Voice frames go back to the DSP for the stock vocoder | Costs CPU time and adds a little latency, but the DSP part is tiny |

### 2.2 Why the split won

- **The DSP part fits.** A small shim reuses the stock C4FM demodulator and slicer that P25 already uses. It only packs
  symbols into a ring buffer and answers a new poll command. It fits in a few hundred bytes.
- **No stock mode is touched.** The shim only runs when the new YSF mode is selected. Every other mode takes the original
  path.
- **The CPU has room.** CPU flash had kilobytes free. The protocol core (written in portable C and compiled with the
  CPU vendor's C compiler) fits there.
- **Easy to test.** The CPU core is plain C. It can be built and tested on a PC against public recordings first.
- **Unknowns are measurable.** The risks (CPU load, loop timing, slicer levels) can be measured without risking stock
  behaviour.

### 2.3 How the pieces talk

- The CPU selects the new mode with the same kind of "set channel" request used for stock modes, but with a new mode
  value that stock firmware never uses. Check that the value is really unreachable from stock code paths, not just
  "unused" (see [lessons-learned.md](lessons-learned.md)).
- The CPU polls the DSP with a **new** command number, outside the range stock firmware uses. Each reply carries a count
  and a few dozen packed symbols.
- At 4800 symbols/s and roughly 50 symbols per reply, the CPU must poll about 90 to 100 times per second while locked.
- The CPU drains the DSP ring several times per main-loop pass, so a slow pass does not lose data as long as the ring is
  big enough.

### 2.4 CPU load

| Build | Mean CPU load (est.) |
| --- | --- |
| First portable C core, unmodified | about 40 % |
| Optimised core (table-driven Viterbi, near data access, cheaper sync test) | about 10 %, worst frame about 12 % |
| Idle hunting with no signal | about 5 % |

The first paper estimate was about 30 %. The measured value was higher. Measure in an emulator before you commit to a
design. See [lessons-learned.md](lessons-learned.md).

## 3. Voice path

DN was done first, because all public test recordings were DN. VW came second.

### 3.1 DN (AMBE+2)

1. The CPU core extracts the 49 voice bits per 20 ms (de-interleave, de-whiten, majority vote).
2. The stock DSP vocoder expects voice in the **DMR 72-bit on-air form**, with its FEC.
3. So the CPU re-encodes 49 bits into the 72-bit DMR form: two Golay words, the DMR pseudo-random mask, and the DMR
   interleave. The Golay code the YSF core already has for the FICH can be reused for this.
4. The 9-byte frame rides in the spare bytes of the same poll command that brings the symbols up. No extra transactions
   are needed for DN.
5. The DSP shim unpacks the frame and calls the stock vocoder entry in its DMR configuration.

Cost on the CPU: well under 1 % extra load and well under 1 KB of code.

### 3.2 VW (full rate)

The 144-bit VW codeword is passed through unchanged. The DSP calls the stock vocoder in its P25 configuration. One VW
frame needs two poll transactions, so VW needs a few more polls per second than DN.

### 3.3 Buffering and pacing

| Buffer | Purpose |
| --- | --- |
| DSP symbol ring | Absorbs CPU main-loop gaps. If it is too small, a slow loop pass drops symbols and you get choppy, robotic voice |
| DSP voice queue (a few frames) | Absorbs jitter between the CPU and the audio clock |
| CPU pre-roll | After a gap, wait until two frames are queued before starting audio. This gives timing slack |

Added latency is roughly 60 to 120 ms. That is fine for a scanner.

### 3.4 Things that went wrong with voice (general lessons)

- **Quiet audio.** Stock digital modes call a routine that raises the volume for digital voice. The new mode did not, so
  YSF was much quieter. Look at what the stock digital modes do around audio unmute, and do the same.
- **Choppy audio.** The DSP symbol ring was sized for the average poll rate, not for the worst CPU loop pass. Enlarge
  it and add an overrun counter so you can see losses.
- **Garbage frames after a dropout.** After a symbol loss, a few misaligned frames still went to the vocoder as noise.
  Gating on how well the DN repetition copies agree removed most of them.
- **Empty queue.** No vocoder call when the queue is empty means silence, not noise. That is the safe default.

## 4. How it was tested offline

Everything was tested on a PC before any device step.

| Stage | Tool / input | Pass criterion |
| --- | --- | --- |
| Reference decoder | A Python decoder written from the spec, with `--selftest` (CRC, Golay, Viterbi round trips, sync with errors) | Self-tests pass |
| Real recordings | Public YSF samples shipped with open-source decoders, for example the repeater sample in DSDcc (<https://github.com/f4exb/dsdcc>) and the IQ test fixture in dsd-neo (<https://github.com/arancormonk/dsd-neo>) | Every frame sync found, every FICH CRC passes, callsigns decode and agree with the header |
| C core on PC | The portable C core built with a desktop compiler | Output byte-identical to the Python reference on the full recordings |
| C core on emulated CPU | The core compiled for the radio's CPU and run in an instruction-level emulator | Same results as the PC build, plus a measured instruction count per frame |
| DSP shim in emulator | A small DSP interpreter runs the stock front end plus the shim on resampled recordings | Symbols and FICH decode match the reference |
| Whole image in emulator | The patched CPU image runs stock menu and runtime jobs | Every existing-path job gives the same result as stock; new-mode jobs end cleanly |
| Noise and loss | Recordings with injected bit errors and dropped symbol runs | Decoder recovers; no hang; no stock-mode change |

Expect the emulator to be wrong sometimes. In this project the DSP emulator mis-ran some floating-point helper routines,
which first looked like a firmware bug. Cross-check odd emulator results with a second method.

## 5. Fail-safe behaviour

- Lost sync: the core hunts again. It never blocks.
- Bad FICH: the frame is skipped.
- DSP does not answer the new poll (for example the stock card file is in place): the screen shows that the DSP image is
  missing and stops polling after a few failures. It does not call any fatal error path.
- Leaving YSF: any stock mode request makes the DSP run the stock path again.
- Stored channels: a YSF channel should be stored so that stock firmware reads it as an ordinary FM channel after a
  revert. See [safety-and-recovery.md](safety-and-recovery.md).

## 6. Status and known gaps (general terms)

| Item | Status |
| --- | --- |
| Offline decode of public DN recordings | Works, bit-exact with the reference |
| VW offline | Works on synthetic and converted data; no public native VW recording was used (unverified on air) |
| V1 | Implemented from the spec, tested only by self-tests (unverified) |
| On-air header / radio ID decode on hardware | Reported working in the reference project |
| On-air voice | Early results were quiet and choppy; fixes for volume, ring size and garbage frames were built. Final quality not confirmed (unverified) |
| Callsign display | Source callsign shown; downlink / uplink fields, radio ID details and GPS data sized but not all built |
| Low-deviation YSF | Not covered by the public spec revision used (unverified) |
| Transmit | Out of scope. The scanner is receive-only |

## 7. Legal

Listening to amateur YSF transmissions is lawful in most countries. Check your local rules anyway.
