# FLEX paging receive (parked, experimental)

> Unofficial community notes. Not affiliated with or endorsed by Whistler.

FLEX was studied and partly prototyped, then parked. This page explains the protocol, the options, why it was parked
and the legal limits. Read the legal note before you do anything with pager traffic.

## 1. Legal note first

- Receiving pager transmissions may be allowed where you live, but **intercepting, using or disclosing pager message
  content is restricted in many countries.**
- In the US, the Electronic Communications Privacy Act covers paging content (18 U.S.C. 2511 and related sections;
  tone-only pagers are an exception). 47 U.S.C. 605 also limits divulging what you receive.
- The UK, Canada, Australia, Germany and many others have similar rules.
- Pager traffic often carries medical and personal data.

Practical rules for development:

- Test with your own pager and your own transmitter, or a source you are authorised to use.
- Do not log, print, store or publish message content. In this project, page text was only decoded in memory. Only
  lengths and short hashes were ever written out.
- This is not legal advice. Check your local law.

## 2. Protocol basics

FLEX is Motorola's one-way paging protocol. There is no fully open spec online. Public descriptions plus the
open-source decoder in multimon-ng (<https://github.com/EliasOenal/multimon-ng>, GPL) give enough to build a receiver.
Cite it; do not copy it.

| Item | Value |
| --- | --- |
| Modes (bit/s / levels) | 1600/2, 3200/2, 3200/4, 6400/4 |
| Symbol rates | 1600 or 3200 symbols/s |
| Modulation | 2-level or 4-level FSK, outer deviation about +/-4.8 kHz (unverified) |
| Frame | 1.875 s. 128 frames make a 4-minute cycle |
| Frame start | Bit sync, then SYNC1 (always 1600 bit/s, 2-level), then the Frame Information Word, then SYNC2 at the data rate |
| Codeword | 32 bits: BCH(31,21) plus a parity bit. Corrects 2 bit errors. Same generator polynomial as POCSAG |
| Interleave | Blocks of 8 codewords, sent one bit of each word in turn |
| Phases | Higher-speed modes carry 2 or 4 parallel "phases" of 88 codewords per frame |
| Message types | Numeric, alphanumeric, tone, binary, secure and others |

US pagers mostly sit in 929 to 932 MHz. There are also VHF, UHF and low-band pager channels. The radio's published
coverage includes these bands (check your manual for your model).

## 3. Options considered

| Path | Idea | Verdict |
| --- | --- | --- |
| **C: record and decode on a PC** | Record FM audio with the radio's own recorder, decode with multimon-ng on a PC | Zero firmware change. Likely works for the 1600 bit/s mode. 4-level and 3200 sym/s modes probably fail through the voice audio path (filtering, de-emphasis, low sample rate). Best first step and the reference for the others |
| **B: CPU samples an analog pin** | A timer interrupt samples the discriminator on a CPU ADC pin, CPU demodulates | Blocked on an unknown: the pin's analog bandwidth. It was only ever used for slow DC readings, so it may be filtered. Also needs a free timer, and the ADC is shared with other readings. Estimated 10 to 30 % CPU |
| **A: new DSP mode** | DSP slices 4-level FSK and streams symbols to the CPU; CPU does sync, BCH and decode | The cleanest design. Uses the same pattern as YSF and APRS. Costs DSP space that YSF and APRS also need |

### 3.1 What was built

All offline, nothing approved for a device:

- A PC BCH encoder / corrector and sync finder with self-tests.
- A synthetic frame builder for testing interleave and correction.
- A PC demod that finds SYNC1 and decodes the Frame Information Word on a public PortaPack test recording. Message text
  was deliberately never printed.
- A CPU-side C core for frame and message decoding, compiled for the radio's CPU but not linked into a release image at
  first.
- An experimental DSP overlay that always outputs 3200 symbols/s. The CPU halves the rate for the 1600 sym/s parts. This
  avoids a rate-switch command.

## 4. Why it was parked

- **Priorities.** YSF and APRS were the goals. FLEX was "assess, maybe add".
- **Space.** YSF and APRS shared the small free DSP space. A FLEX DSP handler competed for it.
- **Unknown audio path.** Path C (zero firmware) needed a real recording through the radio's recorder to know whether
  4-level FLEX survives. Path B needed a scope on a test point.
- **Legal friction.** Testing on real pager traffic needs care. Synthetic data and an authorised source are the only
  clean inputs.
- **Little hobby value compared with amateur modes.**

Later a FLEX entry was added to an experimental build, but on-air behaviour through the radio's audio path at
3200 sym/s was never confirmed (unverified). Treat FLEX as experimental.

## 5. If you pick it up

1. Start with Path C. Record your own test pager on an FM channel with the radio's recorder. Decode on a PC with
   multimon-ng. Check which modes survive.
2. Build a synthetic test set with a FLEX encoder you are allowed to use, so you do not need live traffic.
3. Reuse the YSF split pattern: DSP streams symbols, CPU runs BCH and framing. See [features-ysf.md](features-ysf.md).
4. Size the DSP handler against your free space before writing it. See [dsp-guide.md](dsp-guide.md).
5. Keep the "no content logging" rule in your code and in your CLAUDE.md. See [modding-workflow.md](modding-workflow.md).

## 6. Status summary

| Item | Status |
| --- | --- |
| Spec study | Done (from public sources and multimon-ng) |
| PC BCH, sync and Frame Information Word decode | Done, on a public sample |
| PC message decode | Done in memory only, never printed |
| CPU core | Built; on-device behaviour unverified |
| DSP overlay | Experimental, emulator only (unverified on air) |
| Recommended use | Personal experiments with your own pager only |

## 7. Further reading

| Source | What it gives you |
| --- | --- |
| multimon-ng (<https://github.com/EliasOenal/multimon-ng>) | A working open-source FLEX and POCSAG decoder. Read it for framing, BCH and interleave details. GPL: cite, do not copy |
| Wikipedia, "FLEX (protocol)" | Overview of modes, speeds and frame timing |
| RadioReference wiki, "Discriminator output" | Why voice-band audio is a poor source for fast paging, and why a discriminator tap is better |
| [features-ysf.md](features-ysf.md) | The DSP-streams-symbols, CPU-decodes pattern that a FLEX mode would reuse |
| [safety-and-recovery.md](safety-and-recovery.md) | The rules every device step must follow |
