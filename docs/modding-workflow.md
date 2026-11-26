# Modding workflow

> Unofficial community notes. Not affiliated with or endorsed by Whistler.

This page describes the end-to-end process used to add features, and how to work with Claude Code on a project like
this. The tools are described in [software-and-tools.md](software-and-tools.md). The safety rules are in
[safety-and-recovery.md](safety-and-recovery.md).

## 1. The pipeline

```text
plan -> static analysis -> offline build -> emulator test -> self-tests -> audit -> device step (with rollback)
```

Each stage has an exit rule. Do not skip ahead.

| Stage | What you do | Exit rule |
| --- | --- | --- |
| 1. Plan | State the feature, the mode it adds, where code will run (DSP or CPU), the space it needs and the rollback | A one-page design that names every unknown |
| 2. Static analysis | Find the hooks, the free space and the stock behaviour you depend on. Use a disassembler and decompiler on firmware you are entitled to analyse | Every hook has a written reason why stock modes are unaffected |
| 3. Offline build | Assemble or compile the new code. Patch it into a copy of the image | A diff tool confirms only the allowed byte ranges changed |
| 4. Emulator test | Run stock and patched images side by side on the same jobs | Every existing-path job gives the same result as stock. New-mode jobs end cleanly |
| 5. Self-tests | Every tool has a `--selftest`. Run them all | All pass, or each failure is a missing install, written down |
| 6. Audit | A second, independent pass (another session or agent) checks the diff, the hooks and the fail-safe paths | No blocking finding |
| 7. Device step | The owner runs one approved step, with the rollback written down | Feature behaves, full regression passes |

### 1.1 Plan

Good questions for the plan:

- Can this be done on the DSP side alone? That is the safer route.
- What does the CPU have to send, and what new command or mode value does it need? Is that value really unreachable from
  stock code?
- How much code and RAM, on which processor? Do you have that much proven-free space?
- What is the CPU load? Estimate it, then plan to measure it.
- What is stored, and how does stock firmware read it after a revert?

### 1.2 Static analysis

- Use two tools where you can (for example Ghidra and IDA). Decompilers sometimes drop memory reads or mis-render
  instructions. Cite the raw instruction, not only the decompiled C.
- Keep a no-touch list: boot area, vectors, hardware-control routines. Make your diff tool refuse any change there.
- Find a stock feature that is close to yours and copy its pattern. P25 was the template for YSF.
- Trace what stock screens do on entry and exit (wake the DSP, resume the radio front end, unmute, volume). New screens
  must do the same.

### 1.3 Offline build

- Keep each build reproducible: one builder script, pinned inputs, a hash of every output.
- Have the builder check itself: rebuild twice and compare, and include **negative controls** (deliberately bad patches
  that the checker must reject).
- Keep a record of every built image with its hash and status ("not ready", "audited", "on the radio").

### 1.4 Emulator test

- Run a large set of stock jobs (menus, runtime paths) on both stock and patched images and compare.
- Run the new feature on real public recordings converted to the format the firmware sees.
- Remember the emulator is a model. It can have bugs, and it may not reproduce the real hardware state on entry to a
  screen. See [lessons-learned.md](lessons-learned.md).

### 1.5 Audit

An audit is a fresh pair of eyes, not a rerun by the same author. Give the auditor the diff, the no-touch list, the
hooks with their "why stock is unaffected" notes, and the fail-safe rules. Ask for findings graded blocker / major /
minor.

### 1.6 Device step

See [safety-and-recovery.md](safety-and-recovery.md). One approved step, one change, rollback written, regression after.

## 2. Working with Claude Code

### 2.1 What works well

- **Small, verifiable tasks.** "Write a tool that decodes the FICH from a dibit file, with a selftest that round-trips
  known frames" works much better than "add YSF".
- **Evidence-tagged claims.** Ask for every claim to be tagged, and check the evidence before you trust it.
- **A resume file.** Keep a short file that says where the last session stopped and what is next. Start each session by
  reading it.
- **A scoreboard.** A checklist of milestones, where a box is ticked only after someone opened the evidence it names.
- **Parallel lanes.** Independent questions (DSP space, CPU hooks, protocol reference, test harness) can run as parallel
  subagents. The lead session verifies each result before relying on it.

### 2.2 What to watch for

- An agent will sometimes report a result it did not fully check, or carry over a stale number. Re-run the key command
  yourself.
- Docs go stale fast. When a number changes, search for every place that cites the old value.
- Large files (full decompiles, symbol tables) fill the context. Use targeted searches and read small ranges.
- Long emulator runs can exceed a session. Prefer a fast bit-exact model for big inputs and use the emulator on slices.

### 2.3 Suggested CLAUDE.md for your private workspace

Put a file like this at the root of your **private** workspace. Adjust paths and names. Do not publish your private
workspace.

```markdown
# Session rules

Goal: add <feature> to my scanner as a new, separate mode. Read README.md, resume.md and progress.md first.

## Hard rules
- Add-on, not a rewrite. New feature = new mode value + new menu item. Never change existing decoders.
  Existing paths may only be diverted by a branch taken for the new mode value alone. Every patch point
  states why existing modes are unaffected.
- No device I/O without my explicit approval for that exact step: no COM port, no SD-card writes, no flashing,
  no running vendor updaters or PC software. Build images offline in work/ only.
- DSP (SD-card) changes before CPU flash changes.
- Never touch the boot area, the vector table, or flash erase/write routines.
- Never write power, charger, clock/PLL, watchdog, port-direction or LCD-bias registers. Call stock routines instead.
- New modes fail safe: fall back to scan/idle, never hang, never call the fatal error path.
- Stored data must not break stock firmware after a revert. Check before storing any new value.
- Every device step has its rollback written down before I approve it.

## Files
- Reference trees are read-only: <decompile folder>, <vendor tools folder>. Copy what you need into work/.
- Vendor binaries, extracted images, and disassembler databases stay in work/, which is git-ignored.
  Never commit them.
- Each download goes in its own new folder work/download/<name>/. Treat it as untrusted. Never execute it.
  Read it with `python -I`.
- GPL sources (MMDVM, MMDVMHost, DSD-FME, OP25, multimon-ng, Dire Wolf): read and cite by URL and commit.
  Never paste their code.
- Pager content (FLEX/POCSAG): never print, log or store message text.

## Claims
Tag every claim Confirmed, Inferred, Not found (name the scope searched) or Unknown.
- Confirmed about an image: cite file, location and the evidence.
- Confirmed about the web: cite the URL.

## Code
- Python 3 stdlib (numpy allowed for signal work). Small tools. Each has --selftest that fails if its logic breaks.
- One command runs every selftest.

## Subagents
- Up to N parallel subagents. Each prompt includes these rules and a context budget.
- Each subagent writes only its own deliverables and notes. No edits to shared status files.
- When one finishes, verify its evidence (re-run its selftest, open its cited files) before using the result.

## Session end
Update resume.md, regenerate progress.md with the tool, commit. Do not push.
```

### 2.4 How to brief a parallel lane

A good lane brief has:

1. The shared rules block (copied verbatim from your CLAUDE.md).
2. One goal, in one sentence.
3. Inputs: which docs and files to read, and which not to read whole.
4. Numbered steps.
5. Deliverables: the exact files it may write.
6. A context budget and a stop rule: "If blocked, write what you have, state the blocker and stop. Do not guess past a
   blocker."
7. A short final reply format: milestones met with evidence paths, blockers, questions, next step.

### 2.5 Verifying a lane result

- Re-run its selftests.
- Open the files it cites and check one or two key facts yourself.
- Diff any image it built against the previous one. Every changed byte should be in its stated list.
- If two lanes disagree, a third check settles it. Do not average.
- Record what you verified ("lead re-ran X, read Y") next to the result.

## 3. Repository hygiene

| Keep in git | Keep out of git |
| --- | --- |
| Your own docs and notes | Vendor firmware, updaters, card files |
| Your own tools and their selftests | Extracted images |
| Your own patch sources | Disassembler and decompiler databases |
| Build scripts | Downloads (recordings, specs, installers) |
| A resume file and a scoreboard | Built images |

Use a `.gitignore` that enforces the right-hand column, and check `git status` before each commit.

If you publish anything, publish only your own words and your own code. No vendor bytes, no addresses, no copied vendor
text.
