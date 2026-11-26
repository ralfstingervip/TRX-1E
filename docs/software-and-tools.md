# Software and tools

Unofficial community notes. Not affiliated with or endorsed by Whistler.

This page lists the software a modder needs, what each tool is for, and the working approach that kept the radio safe. Tools are cited by name and URL only. Install them from their official sources and follow their licences.

The vendor firmware files are protected. This guide does not cover unwrapping them, and you must work only with firmware you are legally entitled to analyse in your jurisdiction.

## 1. Analysis tools

| Tool | Used for | Notes |
| --- | --- | --- |
| **Ghidra** (https://ghidra-sre.org/, https://github.com/NationalSecurityAgency/ghidra) | CPU (M16C) disassembly, decompilation, cross-references, and the p-code emulator used for CPU regression tests | Free. Needs a Java JDK (version 21 worked). Has an M16C/60 language. Its semantics had bugs that matter for emulation (see [cpu-firmware-guide.md](cpu-firmware-guide.md)). Ghidra has **no C55x DSP module**. **Ghidra breaks when its install or project path contains a `!` character.** Scripts, headless runs and the emulator all fail. Keep everything on a path without `!`, or reach it through a directory junction or symlink |
| **IDA Pro** (https://hex-rays.com/ida-pro/) | DSP (C55x) disassembly. IDA ships a TMS320C55x processor module. Also a second opinion on the CPU side | Commercial. Export a listing, function list, cross-references and segment map to text, so your own scripts can work from them. IDA can mis-render some C55x parallel and conditional pairs. Cross-check with TI's disassembler |
| **TI C5500 Code Generation Tools** (https://www.ti.com/tool/C55X-CGT or via Code Composer Studio, https://www.ti.com/tool/CCSTUDIO) | Assembling, compiling and linking new DSP code, and disassembling stock bytes for the round-trip gate | Version 4.4.1 was used. Drive it through the compiler front end with the algebraic assembly syntax. Set the target device (the C5507) so early-silicon checks do not reject valid stock encodings. Set the same status-bit modes as the stock code |
| **Renesas NC30 / M16C toolchain** (https://www.renesas.com/, search "M3T-NC30WA" / "C compiler package for M16C") | Compiling and assembling new CPU code; compiling protocol cores to measure CPU load | The evaluation edition was used. Its linker needed a licence server, so the workaround was to merge the generated assembly into one source with absolute sections and let the assembler resolve everything. Exact bytes come from the assembler listing |
| **TI and Renesas documents** | Ground truth for instruction sets, boot formats, memory maps and cycle costs | TI: SPRU371 (C55x CPU), SPRU374 / SPRU375 (instruction sets), SPRA375 (C55x bootloader), SPRS244 (C5507 datasheet). Renesas: the M16C/62P hardware manual and the M16C/60 software manual (instruction cycle tables) |

## 2. Languages and build tools for your own tools

| Tool | Used for |
| --- | --- |
| **Python 3** (https://www.python.org/) | Almost every project tool: boot-table walkers, injectors, diff checkers, free-space scanners, the C55x interpreter, emulator drivers, host reference decoders for YSF, APRS and FLEX, and audit scripts. Keep to the standard library where you can. Run tools in isolated mode (`python -I`) when they read files you downloaded |
| **numpy** (https://numpy.org/) | Signal work only: generating test signals, filter responses, resampling, level fits |
| **Microsoft C/C++ Build Tools (MSVC)** (https://visualstudio.microsoft.com/visual-cpp-build-tools/) | Building the protocol cores (YSF, APRS, FLEX) as native PC programs. The point is to compare their output **bit for bit** with the Python reference and with the emulated M16C build of the same source. Any C compiler works. MSVC was what was installed |
| **Rust** (https://www.rust-lang.org/) | For people who write their own standalone tools, for example a command-line checker or a USB serial utility with tests. Optional. Any language you can test well is fine |
| **Git** (https://git-scm.com/) | Versioning your own scripts and notes. **Never commit vendor binaries**, plain firmware images or disassembler databases. Enforce it with `.gitignore` |

## 3. Radio, SDR and test tools

You need real signals to test decoders before they go near the radio:

- **An SDR receiver** (any RTL-SDR class dongle or better) and SDR software that can record either the FM discriminator output or IQ. Common choices: SDR++ (https://www.sdrpp.org/), SDRangel (https://github.com/f4exb/sdrangel), GQRX (https://gqrx.dk/), SDR# (https://airspy.com/download/).
- **Audio tools**: sox (https://sourceforge.net/projects/sox/) and Audacity (https://www.audacityteam.org/) for resampling and checking recordings.
- **Public test recordings**: discriminator recordings shipped with open-source decoders, or ones that other hobbyists publish, are ideal. They give repeatable inputs for regression tests.
- **A serial terminal or small script** to read data the radio sends over USB (for example KISS frames from an APRS feature).

## 4. Open-source references

These projects were read to understand the public protocols. Cite them, and link to a specific commit when you rely on one detail. **Do not paste their code into your project.** Most are GPL-licensed.

| Project | URL | Useful for |
| --- | --- | --- |
| MMDVM | https://github.com/g4klx/MMDVM | C4FM / YSF modem side: sync patterns, symbol levels, filters |
| MMDVMHost | https://github.com/g4klx/MMDVMHost | YSF frame structure, FICH, DCH and voice frame handling |
| MMDVM_CM | https://github.com/juribeparada/MMDVM_CM | Cross-mode voice conversion (YSF DN to DMR AMBE+2 layout) |
| YSFClients | https://github.com/g4klx/YSFClients | YSF network-side frame formats |
| DSD-FME | https://github.com/lwvmobile/dsd-fme | Multi-protocol digital voice decoding including YSF, P25, DMR and NXDN |
| dsd-neo | https://github.com/arancormonk/dsd-neo | A newer DSD fork, also useful for test captures |
| DSDcc | https://github.com/f4exb/dsdcc | Compact decoder library with YSF support |
| OP25 | https://github.com/boatbod/op25 | P25 Phase 1 and 2 reference, C4FM demodulation and IMBE framing |
| SDRTrunk | https://github.com/DSheirer/sdrtrunk | Trunking and P25 reference in Java |
| multimon-ng | https://github.com/EliasOenal/multimon-ng | FLEX and other paging formats, and AFSK / APRS decoding. Good as a zero-firmware baseline on recorded audio |
| Dire Wolf | https://github.com/wb2osz/direwolf | APRS / AX.25 software TNC. The reference for Bell 202 demodulation and KISS |

Public protocol facts used in these notes (from public specifications and the projects above):

- YSF: C4FM, 4800 symbols/s, 100 ms frames.
- P25 Phase 1: C4FM, 4800 symbols/s.
- APRS: Bell 202 AFSK, 1200 baud, mark 1200 Hz and space 2200 Hz, carrying AX.25 UI frames.
- FLEX: 1600 or 3200 symbols/s, 2- or 4-level FSK, 1600 / 3200 / 6400 bps, with the sync repeating every 1.875 s.

Legal note: receiving amateur-radio YSF and APRS is generally lawful. Decoding paging traffic is restricted in many countries. Check your local law before you use any pager decoder.

## 5. The general approach

The tools matter less than the order you use them in. What worked:

### Offline first, always

1. **Read before you write.** Map the stock code path you want to extend from start to finish before you patch anything.
2. **Host reference first.** Write the protocol decoder in Python, then in portable C. Prove it on recordings.
3. **Emulate the target.** Run the C core compiled for the M16C in the CPU emulator, and the DSP shim in the C55x interpreter. The emulated output must match the host build bit for bit.
4. **Differential regression.** Run stock and patched images side by side over every mode value, every command number and every stock path you can drive. Only the intended cases may differ.
5. **Static audit.** List every changed byte, with its old value and the reason existing behaviour is unchanged. Have a second reviewer (person or agent) check it independently.
6. **Only then a device step**, and only with explicit approval for that exact step and a written rollback. See [modding-workflow.md](modding-workflow.md) and [safety-and-recovery.md](safety-and-recovery.md).

### Self-tests everywhere

- Every tool gets a `--selftest` that fails if its own logic breaks.
- Add negative controls. A tool that checks "only allowed bytes changed" must be shown to fail on a deliberately wrong image.
- Add mutation checks. Change one constant in a patch and confirm the tests catch it.
- Keep one command that runs every self-test, and run it at the start of each session. A missing dependency (numpy, the TI tools, the C compiler) shows up as a failure, and that is what you want.

### Tag your claims

Write each finding as **Confirmed** (you saw the bytes or ran it), **Inferred** (follows from evidence), **Not found** (say where you searched) or **Unknown**. It stops guesses turning into "facts" three documents later.

### Working with Claude Code

- Keep a short rules file (for example `CLAUDE.md`) in your workspace. Put the hard safety rules there: no device I/O without approval, additive changes only, never touch the boot area, never commit vendor files.
- Keep vendor files and build outputs in a git-ignored work folder.
- Treat every download as untrusted. Put each one in its own folder, never run it, and read it only with isolated tooling.
- Ask for evidence (a tool run, a byte check), not just a summary, before you accept an agent's result.

Next: [lessons-learned.md](lessons-learned.md) collects the mistakes that these habits caught, and a few that slipped through.
