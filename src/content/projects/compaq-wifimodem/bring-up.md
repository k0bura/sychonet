---
title: "UART on the Bus"
description: "Phase 0 bring-up: a 16C550 on a breadboard becomes COM1 on the Compaq Portable 486c through the Enhanced Options Slot, with no firmware anywhere"
date: 2026-11-30
---

![Breadboard wired to the breakout board in the options slot](../../../assets/images/compaq-wifimodem/13-breadboard-in-machine.jpg)
![Wide view of the breadboard sitting behind the open 486c](../../../assets/images/compaq-wifimodem/14-breadboard-wide.jpg)

The 486c has a new COM1. It is a TL16C550 on a breadboard, hanging off the options slot by a bundle of jumper wires. DEBUG can read and write its registers. Telemate echoes what I type. No ESP32 on the board yet and no firmware anywhere. That was the whole point of this phase.

## Multimeter first

Bare breakout in the slot, nothing else connected. Four things to settle before any chip went near it.

![Breakout board seated on the slot header, seen from the rear of the machine](../../../assets/images/compaq-wifimodem/12-breakout-in-slot.jpg)

| Slot pin | Reading | Means |
|----------|---------|-------|
| 1, 26, 27 | Continuity to ground, power off | Ground pins are where the pinout says. Numbering is right |
| 15, 16 | Joined, power off. 5V with power on | The +5V pair |
| 17 (SLOT RST) | 0.16V at a DOS prompt | Idles low, so reset is active high. Goes straight to the UART's MR pin, no inverter |
| 21 (COMMCLK) | 2.4V DC average | A clock is running. No oscillator needed on the card |

The clock number needs a caveat. A multimeter on a running clock shows the average. 2.4V average on a 50% duty clock means it swings about 0 to 4.8V. That matters because the 16550's XIN pin is the one input on the chip that wants a full swing, 3.5V minimum for a high. Everything else on it accepts TTL levels. So 4.8V is fine, but it is an estimate from an average. I have not had a scope on it.

Same for reset. I know where it idles. I have not captured the pulse.

I had planned a logic analyzer session here, watching the select line and the strobes while poking ports from DEBUG. Skipped it. The card connects to the slot exactly the way the original modem did. [Tracing the modem](/projects/compaq-wifimodem/modem-teardown/) showed that. So if I had an assumption wrong, the UART would sit there not answering. It would not fight the bus. The scratch register test answers the same question the analyzer would have, and faster.

## The breadboard

![Breakout board with the original Compaq connector soldered on and jumper wires on the header](../../../assets/images/compaq-wifimodem/09-breakout-assembled.jpg)
![Breadboard on the bench before it went in the machine](../../../assets/images/compaq-wifimodem/10-breadboard-bench.jpg)

The 16550 only comes in PLCC-44 now. The DIP-40 is obsolete. So the chip sits in a PLCC to DIP programmer adapter, the kind with two jumpers marked "flash" and "51". Both set to "51". With that the adapter's legs follow the standard DIP-40 16550 pinout. PLCC pins 1, 12, 23, and 34 are no-connects on the chip and have no leg.

![The 16550 in its PLCC adapter, with the 74HCT125 below it](../../../assets/images/compaq-wifimodem/11-breadboard-closeup.jpg)

What is on the board:

- **16550.** Data, three address lines, select, read and write strobes, reset, and clock. All straight from the slot. No buffers.
- **One 74HCT125.** One section gates the interrupt onto slot pin 13, enabled by the UART's OUT2- pin. Same trick every PC serial card uses. The other three sections are tied off.
- **Stand-ins for the ESP32.** SOUT looped back to SIN. CTS-, DSR-, and DCD- tied low. RI- tied high. Nothing floats.
- **Slot pins 49 and 14 left open.** That is IOEN- and BUSRDY-. The original modem leaves both unconnected, so I did too.

Every wire is in the [wiring diagram](/docs/compaq-wifimodem/breadboard-wiring.html). It has a pin map for each chip and a wire list to tick off.

## Slot needs configuring first

First test, before touching the configuration. Wrote 55 to the scratch register at 2FF, read it back. Got 55. Looked like a pass.

Then I noticed it was not my card. The integrated serial port was answering at 2F8 through 2FF. The scratch register test passes against any UART, which is how I fooled myself, and there was already one at that address. My card was not selected at all.

How to tell them apart: read the modem status register at base + 6. My tie-offs hold CTS, DSR, and DCD asserted, which reads `B0`. The integrated port with nothing plugged in reads `00`.

The 486c does not select the slot until a board is added to it in the EISA Configuration Utility. And the utility knew something was there. It said so at startup.

![EISA Configuration Utility reporting that a board has been detected in the Enhanced Options Slot](../../../assets/images/compaq-wifimodem/15-ecu-board-detected.jpg)

"A board has been detected in the Enhanced Options Slot." That is my breadboard it is seeing. I do not know yet which pin it is sensing.

![Step 2 of the utility with the Enhanced slot listed as empty](../../../assets/images/compaq-wifimodem/16-ecu-enhanced-empty.jpg)
![CFG file list with the Enhanced Option Slot Modem Board highlighted](../../../assets/images/compaq-wifimodem/17-ecu-cfg-list.jpg)

Step 2. Highlight "Enhanced (Empty)", press INSERT, and pick `!CPQA010.CFG` from the System Configuration diskette. "Compaq Enhanced Option Slot Modem Board". There is also `!CPQA000.CFG`, the "Serial Board". Have not tried that one.

![Integrated serial port assigned to COM2](../../../assets/images/compaq-wifimodem/18-ecu-serial-a-com2.jpg)
![Enhanced Option Slot assigned to COM1](../../../assets/images/compaq-wifimodem/19-ecu-slot-com1.jpg)

Step 3. The utility gives the slot whichever COM port the integrated serial interface is not using. On this machine "Serial (A)" is COM2. So the card is COM1. 3F8, IRQ4. Swapping the two should be possible. Have not tried.

Step 5, save.

I had planned on COM2 at 2F8, and I didn't realize the slot takes whichever port the built-in one isn't using.

## DEBUG

| Command | Result | Shows |
|---------|--------|-------|
| `D 40:0 7` | `F8 03 F8 02` | BIOS lists COM1 and COM2 |
| `I 3FE` | `B0` | My tie-offs. The card is the one answering |
| `I 3FA` | `01` | Reset reached the chip |
| `I 3FD` | `60` | Transmitter empty |
| `O 3FF 55`, `O 80 00`, `I 3FF` | `55` | Scratch register holds a value |

The write to port 80 in the middle puts a different byte on the bus, so the 55 I read back is coming from the chip instead of a bus that still remembers it.

That table answered most of my open questions. The 486c hands the card a chip select, so there is no decoder on the card. IOEN- and BUSRDY- can stay open. Reset and the strobes work as wired. Also the 486c slot behaves the way the LTE Lite guide says, at least for every signal a UART uses.

## No echo

Telemate on COM1. `COM1=3F8,12,4`, 9600 8N1, flow control off. Typed. Nothing came back.

Back to DEBUG for a polled test. Send a byte, read the line status.

```
-o 3f8 41
-i 3fd
60
```

`60`. Transmitter empty, nothing received. The byte went out and never came back in, with SOUT wired straight to SIN.

Missing wire. BAUDOUT- to RCLK, DIP pin 15 to pin 9. The 16550 does not clock its own receiver. The baud generator's output has to be wired back into the receive clock input. Without it the transmitter runs and the receiver just sits there with no clock. I had it in the wiring table and never put it on the breadboard.

One wire later:

![DEBUG session showing a byte sent and received through the loopback](../../../assets/images/compaq-wifimodem/20-debug-loopback.jpg)

Divisor 12 for 9600, line control 03 for 8N1, send `41`. Line status comes back `61`, which is data ready. Read 3F8 and there is my `41`.

Also, a power cycle resets the line format to 5 data bits. Set the divisor and `O 3FB 03` again before any polled test or the numbers make no sense.

Then Telemate again, and the typed characters echo back! That is the interrupt path working: UART to the 74HCT125 to slot pin 13 to IRQ4. It also means the slot's clock drives XIN directly without a buffer.

Phase 0 is done.

## What I still don't know

- The real high level of the clock on pin 21. Estimated, not scoped.
- What the reset pulse looks like.
- What makes the configuration utility say a board is present.
- Whether `!CPQA000.CFG` behaves any differently.
- Anything about the signals I am not using. DMA, the second interrupt, the 16-bit lines.

None of it blocks the next step.

## Next

Pull the four stand-in wires. Put the ESP32 on the serial side through a 74LVC245A powered at 3.3V. Echo sketch at a fixed baud rate, then baud tracking, then Zimodem.

Also, I still have not tried swapping COM1 and COM2, or the Serial Board config file.
