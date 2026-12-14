---
title: "ESP32 WiFi Modem for Compaq Enhanced Options Slot"
description: "Building an ESP32-based Hayes-compatible WiFi modem that plugs into the Compaq Portable 486c's proprietary 50-pin Enhanced Options Slot"
date: 2025-02-16
---

![Enhanced Options Slot on the Compaq system I/O board](../../assets/images/compaq-wifimodem/01-options-slot.jpg)
![A BBS login screen on the 486c, dialed through the WiFi modem](../../assets/images/compaq-wifimodem/25-bbs-dreamline.jpg)

A Hayes-compatible WiFi modem card for the Compaq Portable 486c's 50-pin Enhanced Options Slot. AT commands in, TCP connections out. No PCMCIA slot required, no external serial cable. Just a custom card that slides in from the rear and gives this luggable a modern internal modem over WiFi. Useful for none other than original DOS terminal software dialing into BBSes.

## Status

It is a modem! The 486c dials a BBS from Telemate. Dial tone, touch tones and a handshake screech come out of the Compaq's own speaker, then `CONNECT` and a login screen in colour. It is still a breadboard hanging off the slot, running on slot power. The firmware is my own and it is at 0.11.2.

Where things stand:

- Phase 1 is done. An ESP32 sits behind the UART through a 74LVC245A at 3.3V. Echo, RTS/CTS flow control and baud tracking all work.
- Slot pin 25 really does drive the Compaq's speaker. Only the LTE Lite guide said so, until a test tone came out of it.
- Phase 2 is done. The firmware joins WiFi, dials TCP hosts with `ATDT`, and handles `+++`, `ATO` and `ATH`. New builds go in over WiFi, so the board stays in the machine.
- Phase 3 works. Dialing takes about 16 seconds, like a real modem, with the sounds. Telnet, a phone book, stored numbers, S registers, saved settings. Part of its test list is still open.
- There is a status display. A small OLED on two more pins, laid out like the WiModem232 Pro's, with a sych0net logo at boot.
- A first schematic of the final card is drawn. Not built.
- The Am5x86 died along the way. The machine runs a 486DX-33 now.
- Next is the rest of the Phase 3 tests, the speaker filter, the external antenna, and measuring the case and the original modem so the card can get an outline.

Progress in detail:

- **[Status display](/projects/compaq-wifimodem/status-display/)**: the OLED, what it shows, the modem lights that went in and came back out, and the boot logo
- **[Modem firmware](/projects/compaq-wifimodem/firmware/)**: Phases 2 and 3. AT commands, updates over WiFi, the dial sequence and its sounds, and the BBS that gave up on me
- **[ESP32 on the serial side](/projects/compaq-wifimodem/serial-link/)**: Phase 1. Level shifting, baud tracking, the speaker pin, and a dead CPU
- **[UART on the bus](/projects/compaq-wifimodem/bring-up/)**: the Phase 0 bring-up, the configuration utility, the DEBUG results, and the one missing wire
- **[Options slot reference](/projects/compaq-wifimodem/options-slot/)**: what every signal does, which direction it goes, and where that information came from
- **[Pinout and wiring](/projects/compaq-wifimodem/pinout/)**: all 50 pins and how the 16C550 and ESP32 hook up
- **[Breadboard wiring diagram](/docs/compaq-wifimodem/breadboard-wiring.html)**: every wire, pin by pin, for Phase 0b and Phase 1. Opens as its own page
- **[Original modem teardown](/projects/compaq-wifimodem/modem-teardown/)**: what Compaq put on their own card and what it says about the slot
- **[Breakout board](/projects/compaq-wifimodem/breakout/)**: getting 50 signals out of a 1.27mm connector without a single via

## Two documents, one slot

The 486c manual has a pin table for the slot and nothing else. Pin numbers and short names. No directions, no polarities, no descriptions.

The Compaq LTE Lite technical guide documents the same 50-pin slot, pin for pin, with a full signal table. Direction, polarity, function, even the configuration registers on the system side. So the pinout here uses the 486c's pin numbers and the LTE Lite guide's descriptions.

The scan of the 486c manual also has mangled names. Q reads as 0, D reads as O. "SLOT-IR08" is really SLOT-IRQB. "XA08" on pin 18 is address bit 0.

That rested on an assumption: the 486c slot and the LTE Lite slot are the same interface. The pin numbers match signal for signal, so it looked safe. Now it is partly confirmed. Every signal the UART uses behaves on the 486c the way the LTE Lite guide says. Data, A0 through A2, select, the strobes, the interrupt, reset, the clock, power. The DMA lines, the second interrupt, and the 16-bit signals are still unverified. I am not using them.

## Architecture

A real 16C550 UART on the bus. The ESP32 behind it on the serial side.

```
486c slot (5V, ISA timing) <=> 16C550 UART <=> TTL serial <=> ESP32 <=> WiFi
```

The UART handles bus timing, registers, FIFOs, and interrupts in hardware. That is what it was made for. The ESP32 sits where a modem's data pump would be and just does serial to WiFi. It never touches the bus.

Why this way:

- **No bus timing risk.** An ISA read strobe is around 500ns. The 16C550 was built for that. An ESP32 polling GPIO would be marginal.
- **No level shifters on the bus.** The 16C550 runs at 5V and connects straight to the slot.
- **8 GPIOs on the ESP32 for the UART side.** Serial, flow control, a few modem control lines. Two more for the status display and one for speaker audio.
- **Real UART behavior for free.** DLAB, loopback, interrupt priorities, FIFO. All in silicon, all things DOS software pokes at.
- **The firmware is only a modem.** No bus code in it anywhere. I planned on flashing Zimodem and ended up [writing my own](/projects/compaq-wifimodem/firmware/).
- **The first test needs no ESP32 at all.** Just the UART on the bus and `DEBUG`. [Done, and it worked](/projects/compaq-wifimodem/bring-up/).

One thing needed solving. DOS sets the baud rate inside the UART and the ESP32 can't see that. The fix is the 16550's BAUDOUT pin. It puts out 16 times the baud rate. The ESP32 measures that frequency and sets its own UART to match. [It works](/projects/compaq-wifimodem/serial-link/), at every rate up to 115200.

The original Compaq modem is partitioned the same way. Custom ASIC next to the connector doing the bus interface, separate processor behind it doing the modem work. No CPU in the bus path. [More on that in the teardown](/projects/compaq-wifimodem/modem-teardown/).

## The connector

![Original modem with the J4 connector removed](../../assets/images/compaq-wifimodem/03-modem-top.jpg)

The slot header on the system I/O board is a shrouded 2x25 at 1.27mm pitch. And it is keyed. Generic 1.27mm sockets and those little pitch adapter boards do not fit. I looked.

The original modem has two 50-pin connectors on it. One on a short edge, one along a long edge. The 486c uses the long edge one. The modem stands upright on it with the phone jacks facing the rear. Desoldered that one. It is the only one I have.

Tried hand-wiring it on a 1.27mm proto board first. Fifty wires on 1.0mm pads with a quarter millimeter between them. No. But the proto board did tell me something useful: the connector seats in it, so the pins are on a plain 1.27mm square grid. That plus one measurement off the modem (2.55mm from the board edge to the first row of holes) was enough to draw a footprint.

So there is a custom breakout now. Original connector on the bottom edge, 0.1" header on top, every pin labeled. [Details here](/projects/compaq-wifimodem/breakout/).

![The breakout board with the original connector soldered on](../../assets/images/compaq-wifimodem/09-breakout-assembled.jpg)
![Breakout standing in the slot](../../assets/images/compaq-wifimodem/12-breakout-in-slot.jpg)

Because there is exactly one connector, the breakout is going to be the permanent carrier. The electronics go on a second board that plugs onto its header. If that board needs a respin, the connector stays put.

## The Plan

### Phase 0a: Look before touching. Done.

Nothing drove the bus in this phase.

First the modem, with a multimeter. Which connector pads reach the bus ASIC:

- Pin 10 (Select) reaches it. A3 through A9 do not. The modem cannot decode its own address, so the system does it. No decoder chip.
- Pin 21 reaches it. The modem took its UART clock from the slot.
- Pin 49 (IOEN-) goes nowhere. Open circuit to everything.
- Pin 14 (BUSRDY-) does not reach the ASIC. No wait states.

[Full results in the teardown](/projects/compaq-wifimodem/modem-teardown/).

Then the machine, with the bare breakout and the same multimeter. Grounds, +5V, reset idling low, a clock on pin 21.

I planned a logic analyzer capture and skipped it. Didn't need it. The card connects exactly the way the original modem did, so a wrong guess would have meant a UART that doesn't answer instead of one that fights the bus.

### Phase 0b: UART on the bus, no ESP32. Done.

16C550 on a breadboard, jumper wires from the breakout. Serial output looped back to its input.

![Breadboard behind the open 486c](../../assets/images/compaq-wifimodem/14-breadboard-wide.jpg)
![DEBUG session: a byte sent and received through the loopback](../../assets/images/compaq-wifimodem/20-debug-loopback.jpg)

1. `DEBUG`: `O 3FF 55` then `I 3FF` reads back `55`. Scratch register. Pass.
2. `I 3FE` reads `B0`. That is my tie-offs, so it is my card answering instead of the built-in port. Pass.
3. BIOS lists COM1 and COM2. Pass.
4. Telemate on COM1 echoes what I type. That exercises interrupts. Pass, after one missing wire.

Two things bit me. I didn't know the slot stays dead until a board is added in the EISA Configuration Utility. And I left off the BAUDOUT- to RCLK wire, so the 16550 transmitted happily and never received anything. [The whole story](/projects/compaq-wifimodem/bring-up/).

### Phase 1: ESP32 on the serial side. Done.

The loopback and the stand-in tie-offs came off. The ESP32 went on through a 74LVC245A powered at 3.3V. [Pin assignments are here](/projects/compaq-wifimodem/pinout/).

1. Echo at 9600, with an ESP32 doing the echoing. Pass.
2. Hardware flow control, with a large text file sent through it. Pass.
3. Baud tracking off BAUDOUT-, at 2400, 19200, 57600 and 115200. Pass.
4. A 1 kHz tone from the ESP32's DAC into slot pin 25. It comes out of the Compaq's speaker. Pass.

Still open from this phase is the external antenna. [The whole story](/projects/compaq-wifimodem/serial-link/), including the CPU that died in the middle of it.

### Phase 2: WiFi bridge. Done.

- WiFi name and password set by AT command, stored in flash
- `ATDT host:port` opens a TCP connection
- Bytes flow both ways, RTS/CTS flow control honored
- `+++` with guard time drops back to command mode, `ATO` returns, `ATH` hangs up
- Firmware updates over WiFi, because USB can't be plugged in while the slot powers the board

It runs from slot power with WiFi at full transmit power. No brownout so far.

### Phase 3: AT command set. Works, with tests left.

Hayes-compatible for Telemate, Telix, Procomm, and friends.

- The full dial sequence. Dial tone, touch tones, ringback, a recorded handshake, then `CONNECT`. About 16 seconds, and the same 16 seconds with the speaker muted
- `NO CARRIER`, `NO ANSWER` and `NO DIALTONE`, each where a real modem would say it
- S registers, `AT&W`, `ATZ`, stored numbers, redial
- Telnet negotiation, so BBSes show their colours
- A phone book, so a dialing directory can hold telephone numbers
- Carrier detect follows the connection. DTR drop hangs up

Incoming calls are out. Nothing calls this modem. [The details, and what is still untested](/projects/compaq-wifimodem/firmware/).

### Phase 4: Polish. Started.

- [Status display](/projects/compaq-wifimodem/status-display/). Works on the breadboard, with a boot logo
- Dial and connect sounds through the system speaker. Done. It would have been a crime not to
- Telnet negotiation and a phone book. Done, they came early
- Final card in the original modem's form factor. First schematic drawn
- Rear plate with the antenna connector
- A cut-out in the case's side plastic for the display
- The speaker filter, with its values settled on the breadboard

## The card

![First schematic of the final card: the slot connector, the 16550, the two 74-series chips and a bare ESP32 module with its own regulator](../../assets/images/compaq-wifimodem/28-card-schematic.png)

There is a first schematic. It is the breadboard circuit with a few changes:

- **A bare ESP32-WROOM-32UE module** in place of the dev board. It has a U.FL connector for the outside antenna. It has to be a version without PSRAM. On the PSRAM ones GPIO16 is taken, and the firmware receives on GPIO16.
- **Its own 3.3V regulator.** An LD1117V33 fed from the slot's 5V. Also a reset button, a boot button, and a 6-pin header for flashing on the bench.
- **No USB on the card at all.** So nothing can backfeed the Compaq's 5V rail by accident.
- **Six 10K pull-ups.** Four of them hold SIN, CTS-, DCD- and RI- inactive while the ESP32 is in reset. The other two are for EN and GPIO0.
- **An LED on GPIO2.** The firmware already lights it while WiFi is connected.
- **A 4-pin header for the display**, in the OLED module's own pin order, so the cable is four wires straight through.
- **Through-hole everywhere except the module.** The 16550 in a PLCC-44 socket, the two 74-series chips in DIP. Easy to solder.

The schematic comes out of a script. The same script runs KiCad's rule check and compares the netlist against the breadboard wiring. All 64 breadboard wires are on the card.

Not built. The regulator, the pull-ups, the buttons and the flashing header are untested. There is no board outline yet, which waits on measuring the original modem. [The schematic as a PDF](/docs/compaq-wifimodem/wifimodem-card.pdf).

## Out the back, and out the side

The case has an opening where the original modem's two phone jacks went.

**Antenna.** A PCB antenna inside this machine sits behind a lot of sheet metal. So the final card gets an ESP32-WROOM-32UE, the module with a U.FL connector, and a short pigtail to an RP-SMA bulkhead in the opening. Regular 2.4GHz antenna screws on from outside. The dev board I am prototyping with has a PCB antenna only. Fine on the bench.

**Status display.** This was going to be a box on a cable, plugged into an RJ12 in the second jack position. Not anymore. The OLED goes inside the machine, glued into a cut-out in the side plastic of the case near the card, on about 10 cm of four-wire cable. [It already works on the breadboard](/projects/compaq-wifimodem/status-display/).

That gets rid of the RJ12, and with it the chance of somebody plugging a phone line into it. Ring voltage is about 90V AC. It would have killed the card.

I considered USB for the display and dropped it. The ESP32 has no native USB, and the dev board's USB port backfeeds the Compaq's 5V rail.

I have not measured the opening yet. Plate, connector position, and pigtail length all wait on that. The cut-out waits on measuring too. Cutting the case can't be undone.

## Key Risks

1. **Power.** The LTE Lite guide gives the slot 350mA at 5V. The ESP32 runs at full WiFi transmit power now and has not browned out, including through a 512 KB download. A long session is still untested.
2. **5V into the ESP32.** Every 16550 output goes through a 3.3V-powered buffer first. No exceptions.
3. **One connector.** No spares. It is soldered to the breakout now and that is where it stays.
4. **Signal integrity.** Three ground pins and a fine-pitch connector. It works on a breadboard with long jumpers, and the echo test passed at 115200. A file transfer at that speed has not been tried.
5. **Clock level.** XIN wants 3.5V for a high. I estimate the slot's clock reaches about 4.8V, from a multimeter average. It works. I have not scoped it.
6. **Cutting the case.** The display goes in a cut-out in the side plastic. No undo on that.
7. **Rear opening not measured.**
8. **One update that never came back.** The modem hung after one firmware update over WiFi and needed a power cycle. Six clean updates since. Cause unknown.
9. **Speaker pin level.** Pin 25 drives the speaker, but I have not measured its DC level. There is a capacitor in series for now.

Retired: the slot not matching the LTE Lite guide, IOEN behavior, a phone line in the display jack, and the speaker pin doing nothing on a 486c.

## Shopping List

- [x] Mating connector (desoldered from the original modem)
- [x] Multimeter
- [x] Breakout PCB (OSH Park, four layers)
- [x] TL16C550CFN in PLCC-44, plus a spare. The DIP-40 is obsolete
- [x] PLCC-44 to DIP-40 adapter for breadboarding
- [x] 74HCT125 (interrupt gate)
- [x] 74LVC245A, run at 3.3V (5V to ESP32 level shifting)
- [x] ESP32 dev board. 30-pin ESP-WROOM-32, PCB antenna
- [x] 470uF bulk cap, 100nF decoupling caps
- [x] 1.8432 MHz oscillator. Bought in case pin 21 had no clock. Not needed
- [x] 74HCT688 address decoder. Bought in case the system did not pre-decode Select. Not needed
- [x] 74HCT04 inverter. Bought in case reset was active low. Not needed
- [ ] Logic analyzer, 8 channels. Have not needed one yet
- [ ] ESP32-WROOM-32UE module with U.FL connector, a version without PSRAM, for the final card
- [ ] U.FL to RP-SMA bulkhead pigtail and a 2.4GHz antenna
- [x] SSD1306 OLED, 128x64
- [ ] Four-wire cable for the display, about 10 cm, and a connector for it
- [ ] 100 ohm resistors and 4.7K pull-ups for the display lines
- [ ] 1K resistor, 47nF and 1uF capacitors for the speaker filter
- [ ] The parts the card schematic adds. Regulator, PLCC-44 socket, resistor network, buttons, headers
- [ ] Plate material for the rear opening

---

## Datasheets

- [Compaq Portable 486c Reference Guide (PDF)](/docs/compaq-wifimodem/Compaq_Portable_486C_Reference_Guide.pdf)
- [Compaq LTE Lite Expansion Options (PDF)](/docs/compaq-wifimodem/Compaq_LTE_Lite_Expansion_Options.pdf)

## References

- [Source Repository](https://github.com/k0bura/compaq-wifimodem): Plan, firmware, reference docs, photos, the breakout board files, the card schematic, and the breadboard wiring diagram
- [Compaq Portable 486c Restoration](/projects/compaq-486c-restoration/): The machine this card is being built for
- [Bitsavers Portable 486c photos](https://bitsavers.org/pdf/compaq/Compaq_Portable_486/pictures/): Where I confirmed how the modem sits in the machine
