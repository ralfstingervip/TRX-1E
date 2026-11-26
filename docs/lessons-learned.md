# Lessons learned

> Unofficial community notes. Not affiliated with or endorsed by Whistler.

Practical lessons from adding YSF, APRS and FLEX to the radio. They are generalised, so they apply to similar projects.
See also [modding-workflow.md](modding-workflow.md) and [safety-and-recovery.md](safety-and-recovery.md).

## 1. What worked

| Practice | Why it paid off |
| --- | --- |
| **Reference decoder first, in Python, from the public spec** | It became the oracle for every later stage. Every C, DSP and emulator result was compared with it |
| **Public test recordings** | Open-source decoder projects ship sample captures. A known recording with known results beats any synthetic test |
| **Portable C core, built on PC and on target** | The same source ran on the PC, on the CPU emulator and on the radio. Output had to be byte-identical at each stage |
| **Split processing** | Small DSP shim, protocol on the CPU. The DSP part fitted; the CPU part was easy to test |
| **Additive patches with a "why stock is safe" note per spot** | Audits were quick. Revert safety was easy to argue |
| **Stock-vs-patched emulator comparison** | Hundreds to over a thousand stock jobs compared on every build. It caught regressions before any device step |
| **Negative controls** | Checkers were fed deliberately bad patches. A checker that passes everything is useless |
| **Bit-exact fast models** | A PC model of the DSP demod that matches the emulator bit for bit ran a 25-minute test track in seconds instead of an hour |
| **Recovery rehearsed with stock files** | When a modified build misbehaved, recovery was routine, not a crisis |
| **Claim tags** | "Confirmed / Inferred / Unknown" made it obvious which facts still needed a test |
| **Independent audits** | Fresh reviewers found real issues (for example a missing step in a level-tracking routine) |

## 2. What wasted time

- **Paper estimates of CPU load.** The first YSF estimate was about 30 %. The emulator measured about 40 %. After
  optimisation it was about 10 %. Measure early.
- **Designing the APRS demod for the CPU.** It measured at 75 % to over 100 % of the CPU. Doing the cost measurement
  first would have pointed straight to the DSP.
- **Stale numbers in many docs.** Space figures, command choices and tool status changed, but old values lived on in
  notes, briefs and docs. Keep one table of truth (files, hashes, status) and point to it.
- **Trusting another agent's or tool's summary.** Several imported claims from an earlier workspace turned out to be
  false (for example bytes counted where the hardware counts words, or a signed / unsigned print mistaken for a decode
  error). Re-verify before you build on a claim.
- **Long emulator runs.** Full-track runs took an hour or more and sometimes outlived a session. Use slices, and a fast
  bit-exact model for whole files.
- **Too many experimental images.** Name and track every image, and mark which ones are not for the device.

## 3. Pitfalls

### 3.1 Tool and path issues

- **Special characters in paths.** One reverse-engineering tool failed on a folder name with a `!` in it. A directory
  junction or a short path without special characters fixed it. Keep your workspace path plain.
- **Toolchain locations move.** A compiler update changed the install folder and a dozen build scripts broke. Keep the
  tool paths in one place.
- **Missing installs look like failures.** A full selftest run once showed many failures. All were missing packages or
  compilers, not code faults. Make each selftest say clearly when a dependency is missing.
- **Installers that need elevation.** Some vendor toolchain installers need admin rights. An agent should not do that.
  Let the owner install them.
- **Module name clashes.** Two build scripts with the same file name in different folders shadowed each other on the
  Python path. Load by file path or use distinct names.
- **Shared output folders.** Two parallel builds writing the same listing file corrupted each other. Give each lane its
  own output folder.
- **Address vs file offset.** A file offset was once quoted as a CPU address. Always say which one you mean.

### 3.2 Emulator fidelity limits

- **Emulators have bugs.** The CPU emulator's processor description had several flag and instruction bugs (signed vs
  unsigned carry, borrow on subtract-with-borrow, a push / pop size mismatch, a sign-extend writing the wrong register).
  The DSP interpreter got some floating-point helpers wrong. Each one first looked like a firmware problem.
- **Fix bugs in one shared place.** A fix made in one lane's private copy did not reach the other lanes. Port fixes to
  the shared emulator and re-run old measurements.
- **State carries over.** Reusing one emulated processor across two comparisons gave a false failure. Use a fresh
  instance for each comparison.
- **The emulator does not know the real entry state.** All emulator tests passed, but on the radio the new screens first
  showed nothing. The menu had put the DSP to sleep and parked the radio front end. Stock screens wake them on entry;
  the new screens did not. Trace what stock screens do on entry and exit, and copy it.
- **Audio level is not in the model.** The emulator showed valid voice frames, but on air YSF was quiet. Stock digital
  modes call a "digital voice active" routine that raises the volume. Check the whole audio chain, not just the bits.

### 3.3 CPU load and timing surprises

- **Worst case, not average.** The worst CPU frame was when sync was lost: the sync test ran on every symbol and the error
  correction searched to the end. Size buffers for the worst frame.
- **Main-loop pass time is unknown until measured.** The DSP ring buffer was sized for the average poll rate. A slow CPU
  loop pass overflowed it and voice dropped out. Add an overrun counter to every ring so you can see losses.
- **Compiler details matter.** Constant tables compiled to slow far accesses. A hot function was called thousands of times
  per frame. Look at the generated code for the inner loop.

### 3.4 Space budgeting

- **Free space is smaller than it looks.** Code that looks unused may still run. Prove a region is dead (for example with
  a canary build that flags any entry) before you put code there.
- **Start a space table on day one.** List each free region, its proven status, and what is planned for it. Update it
  with every build.
- **Display features are expensive.** Parsed APRS positions, paged views and lists cost more code than the decoder
  itself.
- **The DSP is the tightest.** Only a few hundred proven-free bytes were available at first. Move work to the CPU where it
  is cheap there (bit shuffling, re-encoding, queues).
- **Running out forces trade-offs.** In the end, room was made by retiring rarely used stock features. That breaks the
  additive rule. If you go that way, make it the owner's explicit, written decision.

### 3.5 Protocol and design pitfalls

- **"Unused" is not "unreachable".** A mode value that stock code never sets on purpose was still reachable through a
  rare path (a counter or stored byte). An extra check on a second field closed it.
- **Spec errata.** The AX.25 text and real traffic disagree on one detail of the checksum byte order. The YSF spec text
  and its own figure disagree on one interleave size. Trust real recordings and well-tested open-source decoders over a
  single sentence.
- **Bit order is the classic unknown.** Vocoder input order, packing order and polarity all had to be pinned with known
  vectors.
- **Recover cleanly from loss.** After a dropout, a few misaligned frames still produced noise. Gate output on a quality
  measure.
- **Write the interface contract first.** A short written contract for each DSP-to-CPU stream (rate, packing, count,
  what is not included) kept both sides in step.

## 4. Working with AI agents

- Keep each agent's job small and its context budget explicit.
- Agents must write only their own deliverables and notes, not shared status files.
- Verify every result before relying on it: re-run the selftest, open the cited file.
- When a session is cut off, the notes file is what survives. Ask agents to write notes as they go, not at the end.
- Never let an agent approve a device step. Device steps are the owner's call, one at a time.

## 5. A short checklist for your next feature

- [ ] Python reference decoder from the public spec, with selftests.
- [ ] A public recording and its expected results.
- [ ] CPU and DSP cost measured, not guessed.
- [ ] Space table updated.
- [ ] Interface contract written.
- [ ] Entry / exit behaviour copied from a similar stock screen.
- [ ] Stock-vs-patched emulator comparison passes.
- [ ] Independent audit done.
- [ ] Revert safety checked.
- [ ] One approved device step with a written rollback.
