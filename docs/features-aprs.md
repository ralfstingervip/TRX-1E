# Adding APRS receive

> Unofficial community notes. Not affiliated with or endorsed by Whistler.

APRS is a good second feature after YSF. It is simple, well documented and easy to test with free recordings. This page
covers the protocol, the DSP / CPU split, the display, KISS output over USB and the test approach. For the hardware and
firmware structure, see [hardware-overview.md](hardware-overview.md), [dsp-guide.md](dsp-guide.md) and
[cpu-firmware-guide.md](cpu-firmware-guide.md).

## 1. Protocol basics (public specs)

Main references:

- APRS Protocol Reference 1.0.1: <http://www.aprs.org/doc/APRS101.PDF>
- AX.25 Link Access Protocol v2.2: <https://www.ax25.net/AX25.2.2-Jul%2098-2.pdf>
- Dire Wolf, a widely used software TNC: <https://github.com/wb2osz/direwolf> (its docs on 1200 baud demodulation are
  very useful)
- multimon-ng: <https://github.com/EliasOenal/multimon-ng>

Both are GPL. Read and cite them. Do not copy their code.

### 1.1 Physical layer

| Item | Value |
| --- | --- |
| Modulation | Bell 202 AFSK on top of normal FM voice audio |
| Tones | Mark 1200 Hz, space 2200 Hz |
| Bit rate | 1200 bit/s |
| Line code | NRZI: a 0 bit is a tone change, a 1 bit is no change |
| Real-world quirk | Pre-emphasis and de-emphasis tilt the two tones. The 2200 Hz tone is often a few dB weaker or stronger than 1200 Hz ("twist") |

### 1.2 HDLC framing

| Item | Value |
| --- | --- |
| Flag | The bit pattern 01111110 at each end. Idle time is filled with flags |
| Bit stuffing | After five 1 bits in a row the sender inserts a 0. The receiver removes it |
| Abort | Seven or more 1 bits in a row |
| Bit order | Each byte is sent least significant bit first |
| Frame check | 16-bit CRC (the X.25 / ISO 3309 variant), sent low byte first |

### 1.3 AX.25 UI frame (as used by APRS)

```text
flag | destination (7) | source (7) | 0-8 digipeaters (7 each) | control | PID | info (1-256) | FCS (2) | flag
```

- Each address is 6 callsign characters shifted left one bit, plus an SSID byte.
- The last address has its extension bit set.
- APRS uses UI frames with "no layer 3" PID.

### 1.4 APRS info field

The first character of the info field tells you the packet type: position (with or without time stamp), compressed
position, Mic-E (position packed into the destination field), status, message, object, weather, telemetry and others.
APRS101 describes each.

### 1.5 Frequencies

The common APRS frequencies (for example 144.390 MHz in North America, 144.800 MHz in Europe) are in the radio's VHF
range. Check the frequency for your region.

## 2. Where the work runs: demod on the DSP, HDLC on the CPU

### 2.1 Why not all on the CPU

The first plan was simple: take the audio the DSP already sends to the CPU for recording, and do everything on the CPU.
A C core of the full decoder was built and its load was measured in a CPU emulator:

| Part | Share of the CPU (est.) |
| --- | --- |
| Full decoder (two-tone correlator, AGC, clock recovery, HDLC, parse) | **about 75 % to over 100 %**, depending on the build |
| HDLC, CRC and parse only | **about 2 to 3 %** |

The tone demodulator does work for every audio sample. The rest works per bit or per frame. So the demodulator cannot
stay on the CPU, but the rest can.

### 2.2 The split

| Side | Work |
| --- | --- |
| DSP (SD card file) | Two-tone correlation, per-tone level control, bit clock recovery (a simple digital PLL), NRZI decode. Output: a stream of data bits, 1200 per second |
| CPU (flash) | Flag search, de-stuffing, CRC check, duplicate removal, AX.25 and APRS parsing, display, optional USB output |

Why this split works:

- The DSP is much faster than the CPU. The demod is well under 1 % of the DSP.
- The DSP-to-CPU data rate is tiny: 1200 bits/s is 150 bytes/s. One poll reply carries about 100 ms of bits.
- The CPU sees plain bits and finds frames itself. There is no shared framing state to get out of step.
- The DSP part is small, so it fits in the space freed for add-ons.

### 2.3 The bit contract

Write the DSP-to-CPU contract down before you build either side. The one used here:

- Bits are in time order, oldest first.
- Bits are packed least significant bit first, so a flag reads the same as in AX.25 byte assembly.
- A count tells the CPU how many bits in the reply are valid.
- No time stamps, no signal level. The CPU does the rest.

A PC model of the DSP demodulator was written that is bit-exact with the DSP code. That lets you run a full test track
through the "DSP" in seconds instead of an hour in the emulator.

### 2.4 Mode selection

APRS listens to analog FM audio. The radio tunes as for a normal FM channel. A new mode value tells the DSP shim to
start feeding the demodulator. All stock modes take the original path.

One lesson from hardware: the DSP hook only starts when the CPU sends the "set channel" request for the new mode. The
CPU sends that request when the squelch opens. So squelch must open at least once on the APRS screen before anything
can decode.

## 3. Display constraints

The radio's LCD is small: a few rows of about 16 character cells each. A full APRS packet is much longer.

| Approach | Notes |
| --- | --- |
| Raw text first | Show `SOURCE-SSID>info` cut to 16 cells. Simple, robust, and was the first thing built |
| Paged view | One packet across several screens: from, to, path, info, then message or status. Use the up/down keys to page and a select key to step frames |
| Parsed position | Latitude, longitude, speed and course for Mic-E, compressed and plain positions. Costs more code than you might expect (about 1.5 KB for all three formats) |
| Last-heard list | A small list of recent stations. Costs RAM |
| Distance and bearing | Needs a home position, since the radio has no GPS. A rough flat-earth formula is enough |

Filter everything you put on screen: printable characters only, bounded lengths. A bad packet must never crash the
display code.

Space was the main limit. Plan the display features against your free code space early. See
[lessons-learned.md](lessons-learned.md).

## 4. KISS over USB

KISS is the standard simple framing for passing AX.25 frames between a TNC and a PC program. The spec is short:
<http://www.ax25.net/kiss.aspx>. Programs such as Dire Wolf, Xastir, YAAC and APRSIS32 accept KISS input.

The idea:

1. The radio already has a USB serial (CDC) link to the PC, used by the vendor's PC protocol. Stock firmware has a
   transmit ring for it that is drained in the idle loop.
2. After each frame with a good CRC, the new code wraps the frame in KISS (start delimiter, command byte, escaped data,
   end delimiter) and puts it into that ring.
3. If the ring does not have room for the whole frame, the frame is dropped. The new code never waits.
4. A setting turns USB output on or off. It is off by default.

Open questions (unverified): whether the USB serial port stays open to the PC while the radio app runs, and how the link
behaves when no PC program is reading. Test it on your own radio.

The new code only adds bytes to an existing queue. It does not change the stock PC protocol, and stock commands keep
working.

## 5. Test approach

### 5.1 Standard test track

The WA8LMF TNC Test CD (<http://wa8lmf.net/TNCtest/>) is the usual benchmark. Track 1 is about 25 minutes of real
off-air traffic. Published results for hardware and software TNCs on that track are roughly 870 to 1030 decoded frames.

| Decoder | Decoded frames on Track 1 (approx.) |
| --- | --- |
| Reference Python decoder written from the specs (three slicers) | about 963 to 973 |
| Same, emulating the radio's 8 kHz recorder audio | about 969 |
| Bit-exact model of the single-slicer DSP demod | about 962 |
| Common frames between the DSP model and the reference | about 958 |

The few lost frames on the DSP path were mostly 1 or 2 bit errors in weak or tilted frames. More slicers or a
single-bit-fix step would close part of the gap, at a cost in DSP space.

### 5.2 Test ladder

1. **Self-tests**: CRC check value, AFSK round trip of known frames in noise at several sample rates, parse of each
   packet type.
2. **Full track on the PC reference**: count unique good frames.
3. **DSP code in the emulator**: feed the track at the DSP's real sample rate, compare bits with the PC model.
4. **CPU HDLC in the emulator**: feed the bits, compare decoded frames byte for byte with the PC.
5. **Whole CPU image in the emulator**: check the screen text and the USB bytes, and check that every existing-path job
   matches stock.
6. **On air**: only after the steps above, and only with an approved device step and a written rollback.

A zero-firmware baseline is also useful: record an APRS channel with the radio's own recorder and decode the file on a
PC. If that works, the radio's audio path passes AFSK.

## 6. Fail-safe

- Bad CRC, empty buffer or DSP timeout: drop the candidate and keep listening. Never hang, never call a fatal error path.
- The speaker audio is not touched. The channel still works as plain FM.
- If the DSP file is stock, the new poll gets no valid reply. The screen says so and stops polling.
- Nothing is transmitted. The radio is receive-only.
- Rollback is the stock card file for the DSP side and the stock CPU updater for the CPU side. See
  [safety-and-recovery.md](safety-and-recovery.md).

## 7. Status (general terms)

| Item | Status |
| --- | --- |
| PC reference decoder | Works on the standard test track |
| DSP demod + CPU HDLC in emulation | Works end to end, frames match the reference |
| Raw and paged display | Built and emulated |
| KISS over USB | Built; live behaviour on hardware not confirmed (unverified) |
| On-air decode on hardware | Not confirmed at the time of writing (unverified) |

## 8. Legal

Receiving APRS is lawful. It is an open amateur network.
