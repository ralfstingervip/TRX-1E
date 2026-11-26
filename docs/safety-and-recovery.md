# Safety and recovery

> Unofficial community notes. Not affiliated with or endorsed by Whistler.

Read this page before anything touches a radio. The aim is simple: **every change must be one you can undo, and no
change may risk the parts of the radio that let you undo it.**

You modify your radio at your own risk. These notes come with no warranty. Modifying firmware may void your warranty.

## 1. A note on the vendor firmware files

The vendor firmware files are protected; this guide does not cover unwrapping them, and you must work only with firmware
you are legally entitled to analyse in your jurisdiction.

## 2. The safety philosophy

### 2.1 Add, never rewrite

- **Each new feature is a new mode.** It gets its own new mode value and its own new menu item.
- **Existing decoders are not changed.** Analog FM / AM, P25, DMR, NXDN, the trunking decoders and the rest keep their
  original code.
- New code may *call* existing routines or *copy* them. It may not change them.
- If an existing code path must be diverted, the branch is taken **only** for the new mode value. Every other mode runs
  the original instructions.
- For every patched spot, write down why existing modes cannot reach the new behaviour.
- After every change, run a regression check of the stock features (see section 5).

Space can force hard choices. If you ever decide to retire a stock feature to make room, that is a break from
"additive only". Make it a deliberate, written decision by the radio's owner, not something a tool or an agent decides.

### 2.2 DSP before CPU

The radio has two firmware halves (see [hardware-overview.md](hardware-overview.md)):

| Half | Where it lives | How you undo a change |
| --- | --- | --- |
| DSP firmware | A file on the SD card, loaded into RAM at every power-up | Power off, copy the original file back, power on. The DSP has no non-volatile memory of its own |
| CPU firmware | The CPU's internal flash | Re-flash the stock image with the vendor's updater |

The SD-card route is far safer. So:

1. Do everything you can on the DSP side first.
2. Only move to CPU changes when the DSP route is exhausted.
3. Only after you have rehearsed the CPU recovery with stock firmware.

### 2.3 Never touch the boot area

- No writes to the boot code or the fixed vector table at the top of flash.
- No self-flashing: patches must never call flash erase or write routines.
- Keep your modified image inside the address range the vendor's own updates cover. Do not grow into areas the vendor
  never writes.
- The vendor boot loader is your safety net. If it survives, you can always re-flash stock.

### 2.4 Leave hardware control alone

Do not write to the registers for:

- power and battery charging
- clocks and the PLL
- the watchdog
- port direction
- LCD bias / contrast

If new code needs one of these functions, call the existing stock routine the same way stock code does. Never write the
hardware directly.

### 2.5 Fail safe

If the new mode hits an error (lost sync, bad header, a DSP timeout, a missing DSP add-on), it must:

- fall back to the normal scan or idle path,
- never hang,
- never call the firmware's fatal error routine,
- stop polling after a few failures and show a short message.

### 2.6 Stored settings must survive a revert

Anything the new firmware writes to the SD card or the settings must not crash or corrupt **stock** firmware after you
go back to stock.

- Before you store a new mode value in a channel, check how stock firmware handles an unknown value.
- A safer pattern: store a new-mode channel as an ordinary stock channel type (for example FM), plus a flag in a spare
  bit that stock firmware never reads. After a revert, stock sees a normal FM channel.
- Check the vendor PC software too: it may read or rewrite your stored channels.
- Keep any new settings in a separate new file, so stock firmware never opens it.
- Before you rely on a "spare" bit, scan your own backup for channels that already use it.

### 2.7 One approved device step at a time

- Nothing touches the radio without the owner's explicit approval **for that exact step**. That means no serial port, no
  SD-card write, no flashing.
- Before each step, write the rollback down: which file, which method, where the backup is.
- Change one thing per step. Then run the full regression check before the next step.
- An AI assistant must never approve a device step on the owner's behalf.

## 3. Before the first device step

### 3.1 Back up the SD card

1. Power off. Put the card in a PC reader.
2. Copy the **whole card** to two places. Keep one copy off the PC (for example a USB stick).
3. Make a hash list (for example SHA-256) of every file.
4. Keep the original DSP file from **your** card. Do not use a DSP file from a different model or region. Models differ.

A small read-only checker script that verifies the backup and compares its DSP file with your reference copy is worth
writing. Run it on the PC copy, never on the card.

### 3.2 Get the stock CPU updater

Download the official stock CPU updater for **your exact model** from the vendor's website. Hash it and keep two copies.
Using an updater for a different model can change what the radio thinks it is. Check the model name carefully.

### 3.3 Record the stock state

- Photograph the version screen.
- Photograph the settings screens.
- Write down a regression baseline: for each feature, a channel you can actually receive and what you heard.

### 3.4 Rehearse both recovery paths with stock files

Do this **before** any modified file goes near the radio.

| Rehearsal | What you do | Pass |
| --- | --- | --- |
| SD restore drill | Copy your original DSP file back over itself, boot | Radio boots, version screen and regression unchanged |
| Stock CPU re-flash | Run the stock updater over the stock firmware | Updater reports success, radio boots, version unchanged, regression passes |

Write down the COM port, cable, USB port and how long the update took.

## 4. Recovery paths, lowest risk first

### 4.1 Rank 1: restore the SD card file (undoes any DSP change)

1. Switch off. If the power key does not respond, take the batteries out.
2. Put the card in a PC reader.
3. Copy your original DSP file back to the card, with the exact original name and location.
4. Check its hash. Eject. Put the card back. Power on.

Why this always works (as far as was found): the CPU reads the DSP file from the card on every power-up. A bad DSP file
only affects RAM. It cannot block the next load.

### 4.2 Rank 2: re-flash the stock CPU firmware (undoes any CPU change)

The radio has a vendor **"CPU SW Upgrade"** mode for re-flashing firmware. You enter it by holding a key while
connecting the USB cable. The vendor's updater tells you which key (check your manual and the updater's on-screen
instructions).

1. Connect the radio in upgrade mode as the updater instructs.
2. Run the **stock** updater for your model. Select the right COM port.
3. Wait for success. Do not touch anything during the transfer.
4. If the transfer fails part-way, **do not power off.** Run the stock updater again. The vendor states that the boot code
   keeps asking for a CPU load until one succeeds (check your updater's documentation).
5. After several failed tries, change the USB port, the cable or the PC.
6. Some vendors advise a factory reset after a CPU update. Check your manual and decide before you start, so all your
   tests compare the same way.

### 4.3 Rank 3: factory service

If the boot area were ever damaged, only factory-level reprogramming could help. That means opening the case and tools
you do not have. In practice: vendor service. The rules in section 2.3 exist so you never get here.

### 4.4 Not a recovery path: the vendor PC software update

The vendor PC software may offer to update the radio. It would overwrite both halves with stock firmware. It is a flash
operation with the same risk as rank 2. Use rank 1 and rank 2 first. Also note: any routine vendor update removes your
modifications.

## 5. Regression checklist (after every step)

| # | Check |
| --- | --- |
| 1 | Version screen as baseline |
| 2 | Analog FM / NFM / AM channels |
| 3 | Conventional scan stops and resumes |
| 4 | Each digital mode you can receive locally (P25, DMR, NXDN and others) |
| 5 | Each trunking type you can receive locally |
| 6 | Weather / alert features, if your model has them |
| 7 | Search / sweep |
| 8 | Record, then play back |
| 9 | Power off and on once |

Mark anything you cannot receive "n/a", and keep it n/a every time. A step passes only if every line matches the
baseline.

## 6. What failure looks like

| You see | Likely side | Do |
| --- | --- | --- |
| An error screen at boot, or the splash never ends | DSP file | Rank 1 |
| Total freeze, power key does nothing | DSP file | Batteries out, then rank 1 |
| A "DSP not ready" type message while the menu runs | DSP file | Rank 1 |
| Updater error during or after upload, or "no application" | CPU | Do not power off. Rank 2 again |
| Modified CPU boots wrong, resets, or a stock feature differs | CPU | Rank 2 at once |
| Not sure | Either | Rank 1 first, then rank 2 |

## 7. Pre-flight checklist (copy this for each step)

- [ ] Fresh full SD backup in two places, with hashes.
- [ ] Stock DSP file and stock CPU updater hashed, two copies of each.
- [ ] Both recovery paths rehearsed with stock files.
- [ ] Batteries full. For CPU steps: PC on mains, sleep and USB power saving off, vendor PC software closed.
- [ ] The file under test is hashed and matches your build record.
- [ ] It passed the offline tests and an independent audit (see [modding-workflow.md](modding-workflow.md)).
- [ ] A CPU image stays inside the vendor's update range and changes nothing on your no-touch list.
- [ ] DSP route exhausted before this CPU step.
- [ ] No channel stored in the new mode until revert safety is checked.
- [ ] Rollback for this exact step written down.
- [ ] The owner approved this exact step.
- [ ] One change only.
