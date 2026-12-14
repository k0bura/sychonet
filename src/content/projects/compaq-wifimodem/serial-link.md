---
title: "ESP32 on the Serial Side"
description: "Phase 1: an ESP32 takes the place of the loopback wire behind the 16C550. Echo, hardware flow control, baud rate tracking off BAUDOUT, and a test tone through the Compaq's own speaker"
date: 2026-12-09
---

The loopback wire is gone. An ESP32 sits behind the UART now and the 486c talks to it. Echo, flow control, baud tracking, and a tone out of the Compaq's own speaker. All five tests passed. In the middle of it the machine stopped booting, which had nothing to do with the card.

## What changed on the breadboard

The four stand-in wires from [Phase 0](/projects/compaq-wifimodem/bring-up/) came off. The loopback, the two tie-offs to ground, and RI- to +5V. DSR- stays tied low.

In their place:

- **A 74LVC245A powered at 3.3V.** The 16550 is a 5V chip and ESP32 pins are not 5V tolerant. The LVC part takes 5V on its inputs and puts out 3.3V. Four signals go through it on their way into the ESP32: SOUT, RTS-, DTR-, and BAUDOUT-.
- **Nothing the other way.** The ESP32 drives SIN, CTS-, DCD-, and RI- directly. 3.3V is a valid high for the 16550's TTL inputs.
- **The ESP32 dev board.** A 30-pin ESP-WROOM-32 board. Its VIN pin takes 5V from the slot.

The UART side uses the ESP32's second serial port, with hardware flow control. It is all [pin by pin on the pinout page](/projects/compaq-wifimodem/pinout/), and every wire is in the [wiring diagram](/docs/compaq-wifimodem/breadboard-wiring.html).

One rule. USB never goes into the dev board while the slot is powering it. That backfeeds the Compaq's 5V rail. So the board gets flashed out of the machine, or with the Compaq off and the VIN wire pulled. It also means no serial console while it runs.

## Test firmware

A small Arduino sketch. It echoes at 9600 8N1 with RTS/CTS flow control, holds DCD- and RI- inactive, and toggles the on-board LED for every byte it receives. If nothing echoes and the LED toggles, the bytes are arriving and the problem is on the way back.

No console, so three keys typed in the DOS terminal run the other checks:

| Key | What it does |
|-----|--------------|
| Ctrl-R | Prints a status report. UART rate, the rate measured on BAUDOUT-, DTR state, bytes received |
| Ctrl-B | Baud tracking on or off. Off at power-up |
| Ctrl-T | 1 kHz tone on GPIO25 for one second. Each press is one step louder |

## Five tests

Telemate on COM1, same as Phase 0.

| Test | Result |
|------|--------|
| 9600 8N1, flow control off. Type | Characters echo. This time an ESP32 is sending them back instead of a wire |
| Ctrl-R | The report comes back, with the rate the ESP32 measured |
| RTS/CTS on, send a large text file | The echo comes back complete |
| Ctrl-B, then the terminal at 2400, 19200, 57600 and 115200 | Echo follows at every rate |
| Ctrl-T | A tone from the Compaq's speaker, louder with each press |

All five pass! I didn't write down the report text or the byte counts.

## Baud tracking

DOS sets the baud rate by writing a divisor into the 16550. The ESP32 sits on the other side of the chip and can't see that register.

The fix is the 16550's BAUDOUT- pin. It puts out 16 times the baud rate. The ESP32 counts the pulses and sets its own UART to match. At 9600 that is 153,600 Hz. At 115200 it is 1.8432 MHz, which is the slot's clock itself, so 115200 is the ceiling.

Change the speed in the terminal and the ESP32 follows in about a quarter of a second. No command, no setting, nothing saved. The modem firmware's `ATI` page prints what it measures. Mine says 153590 Hz at 9600.

It is the same pin that feeds RCLK. The wire I forgot in Phase 0 has two jobs now.

## The speaker pin

Slot pin 25 is MSPKDRV. Audio into the system speaker. The original modem used it for its dial sounds. The only document that says so is the LTE Lite guide, and nothing had confirmed it on a 486c.

GPIO25 is one of the ESP32's two DAC pins. Wired it straight to slot pin 25. No capacitor, no filter. Pressed Ctrl-T.

A 1 kHz tone out of the Compaq's own speaker, louder with each of the four steps. Pin 25 works on the 486c! So the card needs no speaker of its own, and the modem gets to make modem noises.

DCD- had to move to make room. It was on GPIO25. The ESP32 only has two DAC pins, 25 and 26, so DCD- went to GPIO27.

The bare wire was only for the test. The circuit for the card is a 1K resistor, 47nF to ground, and a 1uF capacitor in series. That smooths the DAC's steps and blocks DC both ways.

## The machine stopped booting

In the middle of this phase the 486c stopped POSTing. The obvious suspect was the breadboard hanging off its bus.

Not the card. It fails the same way with the slot empty. The CPU was dead. The [Am5x86 upgrade](/projects/compaq-486c-restoration/cpu/) is an AMD-X5-133ADZ, which is a 3.45V part, and this machine's socket feeds it 5V. AMD's datasheet gives 4.6V as the absolute maximum. It ran like that for a while and then it didn't.

A 486DX-33 went in and the machine starts again. Everything after this point runs on a DX-33.

## Not done yet

- The 5V rail under WiFi load. The test sketch never turns WiFi on. That gets answered in the next phase.
- The external antenna. The dev board only has a PCB antenna.
- The DC level on pin 25, and whether the machine's volume control does anything to it.

## Next

The plan said flash Zimodem here for a quick win. [That is not what happened](/projects/compaq-wifimodem/firmware/).
