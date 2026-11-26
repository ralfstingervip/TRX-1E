# CLAUDE.md: TRX-1E modding notes

This repo is documentation for adding amateur-radio features to the Whistler TRX-1 / TRX-1E scanner. It holds no code and no firmware. Use it as background when you help someone plan or build a modification in **their own private workspace**.

## Read first

1. `docs/safety-and-recovery.md`: the safety rules. They apply to every device step.
2. `docs/hardware-overview.md`, then `docs/cpu-firmware-guide.md` and `docs/dsp-guide.md`.
3. `docs/modding-workflow.md`: the process, and a suggested `CLAUDE.md` for the user's private workspace.
4. The `docs/features-*.md` page for the feature the user wants.

## Rules when you help a modder

- **Additive only.** A new feature is a new mode with its own menu item. Existing decoders and menus must keep working unchanged.
- **DSP before CPU.** Prefer changes to the SD-card DSP file, which the user can revert by copying the original back. Change CPU flash only after the CPU recovery path has been rehearsed with stock firmware.
- **Never touch** the boot area, the fixed vectors, flash erase or write routines, or the power, clock, watchdog and LCD-bias hardware control.
- **No device I/O without the user's explicit approval for that exact step**, with a rollback written down first.
- **Tag claims** Confirmed (with evidence), Inferred, or Unknown.

## Rules for this repo (it is public)

- Do not add vendor binaries, disassembly, decompiled code, addresses, patch bytes, hashes of vendor images, or text copied from vendor software or manuals.
- Do not add keys, cipher details, or steps for unwrapping protected firmware.
- Do not add personal information (names, emails, local paths, callsigns, serial numbers).
- Cite GPL projects by name and URL. Do not paste their code.
