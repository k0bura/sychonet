---
title: "Enhanced Options Slot Reference"
description: "Signal reference for the Compaq Portable 486c's proprietary 50-pin Enhanced Options Slot, cross-checked against the LTE Lite technical guide"
date: 2025-02-16
---

## Overview

The Enhanced Options Slot is a proprietary 50-pin expansion connector on the Compaq Portable 486c's system I/O board. Separate from the two full-sized EISA slots. Designed for an internal modem or second serial port. Cards slide in from the rear and stand upright on the connector.

It is a subset of the ISA bus. 16-bit data, 10 address lines, two interrupt outputs, DMA, wait states, +5V only. It even hands the card a UART clock.

![Proprietary 50-pin connector on the Compaq system I/O board](../../../assets/images/compaq-486c/options-slot/01-connector.jpg)
![Connector side profile showing pin arrangement](../../../assets/images/compaq-486c/options-slot/02-connector-on-board.jpg)
![Connector slot on the system I/O board](../../../assets/images/compaq-486c/options-slot/03-connector-slot.jpg)

**[Full 50-pin pinout and wiring reference →](/projects/compaq-wifimodem/pinout/)**

## Where this information comes from

Two documents describe the slot.

- **Portable 486c Reference Guide**, Appendix D. Pin numbers and short names. Nothing else. The scan's OCR also confuses Q with 0 and D with O.
- **LTE Lite technical guide**, section 6.4. The same 50 pins with direction, polarity, and function, plus the system-side configuration registers.

The pin numbers in the two tables match signal for signal, so I am treating them as the same interface. That started as an inference. It is now confirmed on a 486c for every signal a UART uses: D0 through D7, A0 through A2, SLOT CS-, the two strobes, SLOT IRQA, SLOT RST, COMMCLK, power, and ground. A [16C550 wired to those pins works as COM1](/projects/compaq-wifimodem/bring-up/). The DMA signals, SLOT IRQB, I/O16-, the high data byte, WAKEUP-, SLOT ON, and the speaker pin are still LTE Lite claims I have not tested. The electrical numbers below (350mA, 2.5us, 20mA) are LTE Lite figures too.

## Signal Descriptions

Directions are from the card's point of view. A trailing `-` means active low.

### Data Bus
- **D0-D7** (Pins 2-9): Low byte. All transfers for 8-bit devices.
- **D8-D15** (Pins 36-29): High byte, 16-bit devices only. Note the order runs backwards across the pins.

### Address Bus
- **A0** (Pin 18): The 486c manual calls this "XA08". It is address bit 0, not bit 8.
- **A1-A2** (Pins 19-20): "Add 1" and "Add 2" in the manual.
- **A3-A9** (Pins 37-43): "Add 3" through "Add 9".

Ten lines, A0 through A9. Enough to decode any standard ISA I/O port.

### Control Signals
- **SLOT CS-** (Pin 10, in): "Select" in the manual. Low when the system's slot logic has decoded a valid I/O address. On the LTE Lite the system generates this for COM1 or COM2. The 486c does the same, once the slot has been configured. The original modem does not even have the upper address lines connected.
- **IOW-** (Pin 11, in): I/O write strobe.
- **IOR-** (Pin 12, in): I/O read strobe.
- **BUSRDY-** (Pin 14, out): Pull low to stretch the bus cycle. Open collector, has to sink 20mA, no longer than 2.5us. The original modem leaves it unconnected. A 16550 is fine without it.
- **SLOT RST** (Pin 17, in): Reset, active high. Idles at 0.16V on the 486c. Wires straight to a 16550's MR pin. Also pulsed for 10ms when SLOT ON toggles, per the LTE Lite guide.
- **I/O16-** (Pin 47, out): Card pulls low to say it does 16-bit transfers. Open collector.
- **SLOT IOEN-** (Pin 49, out): Card pulls low to say it has a valid I/O address decode. The original modem leaves this pin completely unconnected, and a COM port on the 486c works with it open.

### Interrupts
- **SLOT IRQA** (Pin 13, out): The main interrupt. System maps it to IRQ3 or IRQ4.
- **SLOT IRQB** (Pin 46, out): Second interrupt for programmable-address devices. IRQ3, 4, 5, 7, or 9. The 486c scan reads "SLOT-IR08", which is OCR damage, not IRQ8.

### DMA Signals
- **DMA** (Pin 28, in): High while a DMA cycle is in progress. Does the job of ISA's AEN.
- **SLOT DMA-** (Pin 44, out): Card says it can do DMA. Open collector.
- **T-C** (Pin 45, in): Terminal count.
- **SLOT DRQ** (Pin 48, out): DMA request. DRQ1, 3, or 5.
- **SLOT DAK** (Pin 50, in): DMA acknowledge.

### Power and Ground
- **+5V** (Pins 15, 16): 350mA total across both pins.
- **Ground** (Pins 1, 26, 27).

No 12V, no negative rails.

### Miscellaneous
- **COMMCLK** (Pin 21, in): "Mclock" in the manual. 1.8432 MHz, 50% duty. The standard UART clock, supplied by the system. Stops in standby. Live on the 486c. Reads 2.4V average on a multimeter, so roughly a 0 to 4.8V swing. Drives a 16550's XIN directly.
- **Reserved** (Pin 22): Not used.
- **WAKEUP-** (Pin 23, out): "Reserve 2" in the 486c manual. On the LTE Lite, low brings the system out of standby. Leaving it unconnected.
- **SLOT ON** (Pin 24, in): System tells the card to power down or sleep.
- **MSPKDRV** (Pin 25, out): Audio to the system speaker. 5V RMS max into 10K. Confirmed on the 486c. A tone from the ESP32's DAC plays through the speaker.

## Pin numbering

Odd and even pins sit across from each other. Pins 1 and 2 side by side at one end, 49 and 50 at the other. That comes from the silkscreen on the original modem, which labels both of its connectors that way.

## System-side configuration

On the LTE Lite the slot's address decode and interrupt routing are set through I/O-mapped registers, and the system generates the chip select.

| Register | Address | What it does for the slot |
|----------|---------|---------------------------|
| Peripheral Configuration | 0465h | COM1 or COM2 decode, decode enable, IRQA to IRQ3 or IRQ4 |
| Option Slot Configuration | 2865h | Decode range (8, 16, 32, or 64 bytes), IRQB and DMA mapping |
| Option Slot Address Decode | 2C65h | Programmable base address |
| Miscellaneous Options | 3465h | Bit 2 is SLOT ON |

No idea yet whether the 486c has the same registers. Its manual only talks about assigning COM1 or COM2 through the EISA Configuration Utility, and that is how I did it.

## Configuration on the 486c

The slot is dead until a board is added to it in the **COMPAQ EISA Configuration Utility**. Before that, the system does not select the card at all. This is what worked:

![The utility reporting a board in the Enhanced Options Slot](../../../assets/images/compaq-wifimodem/15-ecu-board-detected.jpg)
![CFG file list on the System Configuration diskette](../../../assets/images/compaq-wifimodem/17-ecu-cfg-list.jpg)
![Enhanced Option Slot assigned to COM1](../../../assets/images/compaq-wifimodem/19-ecu-slot-com1.jpg)

1. With a card fitted, the utility announces "A board has been detected in the Enhanced Options Slot" and tells you to add it.
2. Step 2. Highlight "Enhanced (Empty)" and press INSERT. Choose `!CPQA010.CFG`, "Compaq Enhanced Option Slot Modem Board", from the System Configuration diskette. `!CPQA000.CFG`, "Compaq Enhanced Option Slot Serial Board", is right below it. I have not tried that one.
3. Step 3. The utility assigns the slot the COM port the integrated serial interface is not using. On my machine "Serial (A)" is COM2, so the slot is COM1.
4. Step 5. Save.

COM1 is IRQ4 and port addresses 3F8-3FF. COM2 is IRQ3 and 2F8-2FF.

I got caught on this one. With the slot unconfigured, a UART test at the built-in port's address still passes, because the built-in port answers it. Read the modem status register at base + 6 to see who is really there. The built-in port with nothing plugged in reads `00`.

The manual also describes setting jumpers on the option board, or using a generic ISA adapter definition and editing the resources by hand. The original Compaq modem has no jumpers or switches on it at all. So "set the jumpers on the modem" is generic manual text, and the card is not picking its own COM port.

## What the diagnostics say

The LTE Lite guide's error code table tests the internal modem as a plain UART. DLAB bit, THRE bit, Data Ready bit, TX/RX buffer, interrupt on COM1 or COM2, control signals. So whatever is on the card, the host expects an ordinary 16450/16550 register set at a COM port address.

## References

- [Compaq Portable 486c Reference Guide (PDF)](/docs/compaq-wifimodem/Compaq_Portable_486C_Reference_Guide.pdf)
- [Compaq LTE Lite Expansion Options (PDF)](/docs/compaq-wifimodem/Compaq_LTE_Lite_Expansion_Options.pdf)

*Pin names from the Compaq Portable 486c Reference Guide, Part Number 128984-001, November 1991. Directions, functions, and registers from the Compaq LTE Lite guide, section 6.4.*
