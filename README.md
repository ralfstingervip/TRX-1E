# TRX-1E Modding Notes

Community documentation for adding **amateur-radio features** to the Whistler TRX-1 / TRX-1E scanner. Examples are Yaesu System Fusion (YSF) receive, APRS decode and FLEX paging.

> **Unofficial.** This project is not affiliated with, endorsed by or supported by Whistler. "Whistler", "TRX-1" and "TRX-1E" are named only to say which hardware these notes are about.

## What this repo is

- **Documentation only.** The notes are written from scratch and describe the architecture, the tools and the methods.
- **No firmware.** There are no vendor binaries, no disassembly, no decompiled code, no addresses or patch bytes, and no keys or decryption details.
- **Written for Claude Code users.** Clone it, open Claude Code in the folder, and the AI loads [`CLAUDE.md`](CLAUDE.md) and the guides below.

## Start here

| Doc | For |
| --- | --- |
| [docs/safety-and-recovery.md](docs/safety-and-recovery.md) | **Read first.** How to avoid bricking the radio, and how to get back to stock. |
| [docs/hardware-overview.md](docs/hardware-overview.md) | The two-processor design (M16C CPU and C55x DSP), how they talk, and the signal path. |
| [docs/cpu-firmware-guide.md](docs/cpu-firmware-guide.md) | The CPU side: menus, modes, scan loop, and how to add features without breaking existing ones. |
| [docs/dsp-guide.md](docs/dsp-guide.md) | The DSP side: what it does, C55x basics, adding a new DSP mode, and the space and cycle budget. |
| [docs/software-and-tools.md](docs/software-and-tools.md) | The software you need: Ghidra, IDA, TI and Renesas compilers, Python, and open-source references. |
| [docs/modding-workflow.md](docs/modding-workflow.md) | The process from plan to device step, and how to run it with Claude Code. |
| [docs/features-ysf.md](docs/features-ysf.md) | Adding YSF / C4FM receive. |
| [docs/features-aprs.md](docs/features-aprs.md) | Adding APRS (Bell 202 AFSK, AX.25). |
| [docs/features-flex.md](docs/features-flex.md) | FLEX paging: options and legal notes. |
| [docs/lessons-learned.md](docs/lessons-learned.md) | What worked, what wasted time, and the pitfalls. |

## Ground rules for contributors

1. **Never commit vendor files.** That covers firmware images, updater programs, SD card files, databases from disassemblers, and screenshots of vendor software. `.gitignore` blocks the common ones.
2. **Your own words only.** Do not paste vendor code, manual text or GPL source. Link to open-source projects instead.
3. **No protection-bypass details.** Do not publish keys, cipher details or unwrapping steps.
4. **Work only on firmware you are legally entitled to analyse in your country, on a radio you own.**
5. **Respect the law on reception.** Amateur YSF and APRS are open. Pager and some other traffic are restricted in many places (for example US 18 USC 2511).

## Disclaimer

Modifying firmware can damage your radio and void its warranty. These notes come with no warranty of any kind. You use them at your own risk.
