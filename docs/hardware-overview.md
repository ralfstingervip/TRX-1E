# Hardware overview

Unofficial community notes. Not affiliated with or endorsed by Whistler.

This page describes how the TRX-1 / TRX-1E scanner is put together, as far as a modder needs to know it. It is based on public part data, public TI and Renesas documents, and static analysis notes. Anything marked **(unverified)** is an inference that has not been confirmed on hardware.

The vendor firmware files are protected. This guide does not cover unwrapping them, and you must work only with firmware you are legally entitled to analyse in your jurisdiction.

## 1. The big picture

The radio has two processors that split the work:

| Processor | Family | Job |
| --- | --- | --- |
| Main CPU | Renesas M16C/62P (16-bit microcontroller with on-chip flash) | User interface, keypad, LCD, menus, scanning, trunking logic, channel database, SD card (FAT file system), USB link to the PC, mode selection, audio routing decisions |
| DSP | Texas Instruments TMS320C55x (fixed-point DSP) | Sampling the discriminator audio, digital demodulation, frame sync, decoders for the digital modes, the voice vocoder, audio output to the codec |

Around them sit the usual scanner parts: the RF front end and PLL synthesiser, the IF chain with an FM discriminator, an audio codec (ADC and DAC) that the DSP drives, a USB bridge chip, and the SD card slot.

### Where the part numbers come from

The TRX series grew out of an older GRE scanner, the PSR-800. Its public FCC filing (FCC ID ADV0602902, see https://fccid.io/ADV0602902) includes a parts list. That list names:

- a TMS320VC5507 DSP,
- a TLV320AIC14 audio codec,
- an M16C/62P CPU (a 384 KB flash part),
- a Fujitsu dual PLL synthesiser.

No public FCC filing or teardown for the TRX-1 itself was found. The TRX-1 most likely keeps the same DSP and codec **(unverified)**. Its CPU firmware is larger than 384 KB, so it must use a bigger member of the same CPU group, for example a 512 KB flash part **(unverified)**.

## 2. Block diagram

```text
                     +----------------------------------------------+
 Antenna -> RF front | IF filter -> FM discriminator                |
 end + PLL synth --> |        |                                     |
                     +--------|-------------------------------------+
                              |  baseband audio (analog)
                              v
                     +------------------+         +-----------------+
                     |  Audio codec     |  I2S /  |   TI C55x DSP   |
                     |  ADC  ---------->|-------->| demod, sync,    |
                     |  DAC  <----------|<--------| decoders,       |
                     +------------------+  serial | vocoder         |
                              |                   +--------^--------+
                              v                            |
                          Speaker amp            framed serial link
                                                 (commands, status,
                                                  boot image stream)
                                                           |
 Keypad, LCD, LEDs <--> +----------------------------------v--------+
 SD card (FAT)    <---> |  Renesas M16C/62P CPU                      |
 USB bridge (PC)  <---> |  UI, menus, scan loop, trunking, database, |
 PLL control      <---- |  mode selection, DSP control               |
                        +--------------------------------------------+
```

The CPU also has a direct analog input from the discriminator. The notes suggest it is used only for a simple centre-tuning check, not for decoding **(unverified)**. The CPU never sees demodulated digital symbols on its own. Anything digital has to come from the DSP.

## 3. Signal path for a digital channel

1. The CPU picks a frequency and a mode (from a channel record, a scan list or a trunking decision).
2. The CPU programs the PLL and sends the DSP a "set channel" command. One byte in that command, the **mode byte**, tells the DSP which demodulator and decoder chain to run.
3. The DSP takes discriminator samples from the codec in fixed-size blocks (one block every 20 ms in the modes studied).
4. For four-level FSK modes (P25 Phase 1 C4FM, and by extension YSF), the DSP runs a symbol-clock recovery and a slicer, looks for the frame sync pattern, and decodes the frame.
5. Control data (talkgroups, IDs, link control) goes back to the CPU through query commands.
6. Voice frames go to the DSP's own vocoder library. The decoded audio goes to the codec DAC and the speaker. The CPU only decides on mute, volume and recording.

For analog FM and AM, the DSP mostly passes audio through, and the CPU handles squelch and scan decisions.

## 4. How the two processors talk

The link is a synchronous serial port. The CPU is the clock master. Words are sent most significant byte first. A few extra GPIO lines carry "ready / busy" handshakes and the DSP reset and boot-mode pins.

### Command frames

In plain terms:

- Every exchange is started by the CPU. The DSP never speaks unasked.
- A normal frame has a fixed length: one command byte, a fixed-size payload and a checksum byte.
- The DSP answers with a frame of the same shape. The reply carries the command number with its top bit set, so the CPU can check that the reply matches the request.
- A few bulk replies use a longer fixed frame, or are followed by a separate data block.
- Stock firmware uses a contiguous block of low command numbers. Higher numbers are unused by the stock CPU. A stock DSP answers an unknown command with a harmless filler reply. That is what makes it possible to add new commands for new features without touching the existing ones (see [dsp-guide.md](dsp-guide.md)).

### Status polling

A dedicated status command returns two 16-bit status words. Individual bits mean things like "carrier present", "frame sync found" and "new data of type X is ready".

Almost every query in the CPU firmware follows the same pattern:

1. Poll the status words.
2. If the "ready" bit for this data type is clear, return the cached copy (or nothing).
3. If it is set, send the query, check the reply number, copy the payload into a RAM cache and mark it valid.

A few status bits are not used by the stock firmware. New features can claim those bits, or (more simply) use their own new query command and carry a "how many bytes are valid" count in the reply.

### Timeouts and failure handling

The CPU waits a bounded time for each reply. If the DSP stops answering, the CPU shows a "DSP not ready, power-cycle" message and the UI keeps running. A new feature must never make the DSP stall long enough to trigger this. In practice that means:

- never block or spin inside the DSP command handler,
- answer every command within the stock timing,
- fall back to idle on any error.

## 5. How the DSP firmware gets loaded

The DSP has no flash memory of its own. Its program lives in on-chip RAM and is reloaded on every power-up:

1. At power-on the CPU holds the DSP in reset and sets its boot-mode pins to "serial boot".
2. The CPU opens the DSP image file in the root of the SD card.
3. The file is stored in a vendor-protected form. This guide does not cover how the CPU handles that.
4. What the DSP finally receives is a standard **TI C55x boot table**, the format the DSP's ROM bootloader understands. TI documents it in application note SPRA375 (https://www.ti.com/lit/pdf/spra375). In short, it holds:
   - an entry point,
   - a short list of register settings (for example the clock multiplier) with optional delays,
   - a list of sections, each a byte count, a load address and the data,
   - a zero count that ends the table.
5. The CPU streams the table to the DSP one 16-bit word at a time and waits for the DSP's handshake line after each word.
6. When the table ends, the bootloader jumps to the entry point and the DSP application starts.

What this means for a modder:

- **You cannot brick the DSP.** The C5507 always starts from its on-chip ROM bootloader after reset, and that ROM cannot be changed. A bad image only affects the current power-up.
- **Recovery is a file copy.** Power off, put the original DSP file back on the SD card with a PC card reader, power on. That is why DSP changes are the safest place to start. See [safety-and-recovery.md](safety-and-recovery.md).
- The CPU checks sizes while streaming. A malformed table makes the radio stop with an error screen, but you can still power it off.
- The boot table itself has no checksum. That makes the loader simple, but it also means a wrong byte is only caught when the code runs. Build tools must check their own output.
- The vendor PC software can rewrite the DSP file during an official update. That also removes any custom DSP image.

## 6. CPU firmware loading (for contrast)

The CPU firmware lives in the M16C's internal flash. It is replaced through a vendor boot loader that runs when you hold a key while connecting USB ("CPU SW Upgrade" mode). That boot area sits in a reserved part of flash, and the application image never overwrites it. As long as you never write to the boot area, a failed CPU update can be repeated with stock firmware. This is riskier than a DSP change and should come second. See [safety-and-recovery.md](safety-and-recovery.md) and [cpu-firmware-guide.md](cpu-firmware-guide.md).

## 7. TRX-1 versus TRX-1E

The notes cover both models. As far as the analysis shows:

| Topic | TRX-1 | TRX-1E | Notes |
| --- | --- | --- | --- |
| Hardware platform | M16C/62P CPU + C55x DSP | Same families | The vendor updaters treat both as the same boot platform. Same MCU is likely **(unverified)** |
| CPU firmware | Older application branch | Separate, newer branch | Both are listed separately on the vendor download page. The TRX-1E image holds roughly 25 KB of code with no counterpart in the TRX-1 image |
| Free CPU flash | Several tens of KB after the image end | Much less | On the TRX-1E, add-ons only fitted after some stock features were closed (see [cpu-firmware-guide.md](cpu-firmware-guide.md)) |
| DSP image | Older revision | Newer revision on the SD card | Same boot-table format. The newer one has a different entry point, fewer sections and moved routines, so every DSP patch needs re-mapping |
| Band plans | Includes the North American plans | Rejects the North American band-plan choices and falls back to a European one | Fits the TRX-1E being the export model **(unverified)** |
| USB | Vendor driver lists its device ID | Different USB product ID | On Windows the generic USB serial (CDC) driver binds to the TRX-1E |
| PC software | Vendor PC application | Different vendor PC application version | How the TRX-1E software treats add-on data is **(unverified)** |

Practical advice:

- **Find out exactly which model and firmware versions you have** before you start (the radio's version screen shows the CPU and DSP versions).
- Do not mix analysis from one model's image with patches for the other. Routine locations, RAM layout and free space all differ.
- If you port a patch, map every reference (code targets, RAM variables, ROM tables) from the old image to the new one with a tool. Then verify the bytes at each mapped site, not just the address arithmetic.

## 8. Open hardware questions

These were never settled from the firmware alone:

- the exact CPU and DSP crystal frequencies (all load figures in these notes assume a clock; see the guides),
- whether the DSP firmware arms the DSP's watchdog,
- the analog filtering before the codec, and the scale of discriminator samples (Hz per count),
- the exact DSP part number on the TRX boards.

A board photo, or a scope on the clock pins, would settle the first and last. Please share findings with the community if you open your radio.
