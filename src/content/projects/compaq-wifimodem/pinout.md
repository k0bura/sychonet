---
title: "Enhanced Options Slot Pinout"
description: "Complete 50-pin connector pinout for the Compaq Portable 486c Enhanced Options Slot, with 16C550 and ESP32 wiring and the breadboard wiring diagram"
date: 2025-02-16
---

## 50-Pin Connector Pinout

"Dir" is from the card's point of view. In means the system drives it. A trailing `-` means active low.

The first name is what the 486c manual calls the pin. The second is the LTE Lite guide's name, which is where the direction and function come from. See the [options slot reference](/projects/compaq-wifimodem/options-slot/) for why I trust the second column.

Pins are numbered odd and even across the two rows. 1 and 2 are side by side at one end, 49 and 50 at the other.

### Pins 1-25

| Pin | 486c name | LTE Lite name | Dir | Function |
|-----|-----------|---------------|-----|----------|
| 1 | Ground | GND | - | Ground |
| 2 | Data Bit 0 | DB00 | I/O | Data, low byte |
| 3 | Data Bit 1 | DB01 | I/O | |
| 4 | Data Bit 2 | DB02 | I/O | |
| 5 | Data Bit 3 | DB03 | I/O | |
| 6 | Data Bit 4 | DB04 | I/O | |
| 7 | Data Bit 5 | DB05 | I/O | |
| 8 | Data Bit 6 | DB06 | I/O | |
| 9 | Data Bit 7 | DB07 | I/O | |
| 10 | Select | SLOT CS- | In | System has decoded a valid I/O address. Confirmed on the 486c |
| 11 | IOW | SIOWC- | In | I/O write strobe |
| 12 | IOR | SIORC- | In | I/O read strobe |
| 13 | IRQ | SLOT IRQA | Out | Interrupt, mapped to IRQ3 or IRQ4 |
| 14 | Bus Ready | BUSRDY- | Out | Pull low for wait states. Open collector, 2.5us max. Left open |
| 15 | +5V | +5 VDC | - | Power, 350mA total with pin 16 |
| 16 | +5V | +5 VDC | - | |
| 17 | RST | SLOT RST | In | Reset, active high. Idles at 0.16V on the 486c |
| 18 | XA08 | SA0 | In | Address bit 0 |
| 19 | Add 1 | SA1 | In | Address bit 1 |
| 20 | Add 2 | SA2 | In | Address bit 2 |
| 21 | Mclock | COMMCLK | In | 1.8432 MHz UART clock. Running on the 486c |
| 22 | Reserve 1 | Reserved | - | Not used |
| 23 | Reserve 2 | WAKEUP- | Out | Wakes the system from standby. Leave open |
| 24 | Slot-on | SLOT ON | In | Card low-power control |
| 25 | SPKDRV | MSPKDRV | Out | Audio to system speaker. Works on the 486c |

### Pins 26-50

| Pin | 486c name | LTE Lite name | Dir | Function |
|-----|-----------|---------------|-----|----------|
| 26 | Ground | GND | - | Ground |
| 27 | Ground | GND | - | Ground |
| 28 | DMA | DMA | In | High during a DMA cycle |
| 29 | Data Bit 15 | DB15 | I/O | Data, high byte (16-bit devices) |
| 30 | Data Bit 14 | DB14 | I/O | |
| 31 | Data Bit 13 | DB13 | I/O | |
| 32 | Data Bit 12 | DB12 | I/O | |
| 33 | Data Bit 11 | DB11 | I/O | |
| 34 | Data Bit 10 | DB10 | I/O | |
| 35 | Data Bit 9 | DB09 | I/O | |
| 36 | Data Bit 8 | DB08 | I/O | |
| 37 | Add 3 | SA3 | In | Address bit 3 |
| 38 | Add 4 | SA4 | In | Address bit 4 |
| 39 | Add 5 | SA5 | In | Address bit 5 |
| 40 | Add 6 | SA6 | In | Address bit 6 |
| 41 | Add 7 | SA7 | In | Address bit 7 |
| 42 | Add 8 | SA8 | In | Address bit 8 |
| 43 | Add 9 | SA9 | In | Address bit 9 |
| 44 | SLOT-DMA- | SLOT DMA- | Out | Card can do DMA. Open collector |
| 45 | T-C | T-C | In | DMA terminal count |
| 46 | SLOT-IRQB | SLOT IRQB | Out | Second interrupt: IRQ3, 4, 5, 7, or 9 |
| 47 | IO16 | I/O16- | Out | Card supports 16-bit transfers. Open collector |
| 48 | SLOT-DRQ | SLOT DRQ | Out | DMA request |
| 49 | SLOT-IOEN | SLOT IOEN- | Out | Card has a valid I/O address decode. Left open, works without it |
| 50 | SLOT-DAK | SLOT DAK | In | DMA acknowledge |

The scan of the 486c manual actually reads "SLOT-IR08", "SLOT-OMA-", "SLOT-ORO", "SLOT-OAK", and "1016" for pins 46, 44, 48, 50, and 47. That is OCR turning Q into 0 and D into O. The names above are the corrected ones.

## Wiring diagram

This is the circuit on the breadboard. The solid parts are Phase 0b. The dashed parts went on in Phase 1. All of it works on the machine.

<svg viewBox="0 0 910 300" role="img" aria-label="The slot's bus signals go straight to the 16550. Its interrupt returns to slot pin 13 through a 74HCT125 gate. In Phase 1 the 16550's 5 volt outputs reach the ESP32 through a 74LVC245A powered at 3.3 volts, and the ESP32 drives the 16550 inputs directly." style="display:block;width:100%;max-width:910px;height:auto;margin:1rem 0;color:#c0c0c0;font-family:monospace">
<defs><marker id="wd-ah" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0 L10 5 L0 10 z" fill="currentColor"/></marker></defs>
<g fill="none" stroke="currentColor" stroke-width="1.5">
<rect x="10" y="60" width="120" height="120" rx="4"/>
<rect x="330" y="60" width="140" height="120" rx="4"/>
<rect x="330" y="230" width="140" height="50" rx="4"/>
<rect x="600" y="50" width="120" height="60" rx="4" stroke-dasharray="5 4"/>
<rect x="790" y="50" width="110" height="150" rx="4" stroke-dasharray="5 4"/>
<line x1="130" y1="90" x2="330" y2="90" marker-end="url(#wd-ah)" marker-start="url(#wd-ah)"/>
<line x1="130" y1="140" x2="330" y2="140" marker-end="url(#wd-ah)"/>
<line x1="400" y1="180" x2="400" y2="230" marker-end="url(#wd-ah)"/>
<polyline points="330,255 70,255 70,180" marker-end="url(#wd-ah)"/>
<line x1="470" y1="80" x2="600" y2="80" marker-end="url(#wd-ah)" stroke-dasharray="5 4"/>
<line x1="720" y1="80" x2="790" y2="80" marker-end="url(#wd-ah)" stroke-dasharray="5 4"/>
<line x1="790" y1="160" x2="470" y2="160" marker-end="url(#wd-ah)" stroke-dasharray="5 4"/>
</g>
<g fill="currentColor" font-size="12" text-anchor="middle">
<text x="70" y="112" font-weight="600" fill="#ffcc00">Slot J22</text>
<text x="70" y="130" font-size="11">breakout</text>
<text x="70" y="145" font-size="11">header</text>
<text x="400" y="112" font-weight="600" fill="#ffcc00">U1 16550</text>
<text x="400" y="130" font-size="11">TL16C550CFN</text>
<text x="400" y="145" font-size="11">5 V</text>
<text x="400" y="252" font-weight="600" fill="#ffcc00">U2 74HCT125</text>
<text x="400" y="268" font-size="11">IRQ gate, 5 V</text>
<text x="660" y="76" font-weight="600" fill="#ffcc00">U3 74LVC245A</text>
<text x="660" y="93" font-size="11">powered at 3.3 V</text>
<text x="845" y="122" font-weight="600" fill="#ffcc00">ESP32</text>
<text x="845" y="139" font-size="11">dev board</text>
<text x="230" y="83" font-size="11">D0-D7</text>
<text x="230" y="133" font-size="11">A0-A2 CS- IOR- IOW-</text>
<text x="230" y="155" font-size="11">RST CLK</text>
<text x="408" y="209" font-size="11" text-anchor="start">INTRPT, OUT2-</text>
<text x="200" y="248" font-size="11">IRQA, slot pin 13</text>
<text x="535" y="73" font-size="11">SOUT RTS- DTR-</text>
<text x="535" y="95" font-size="11">BAUDOUT-</text>
<text x="755" y="73" font-size="11">3.3 V</text>
<text x="630" y="153" font-size="11">SIN CTS- DCD- RI- direct</text>
<text x="750" y="36" font-size="11">added in Phase 1</text>
</g>
</svg>

The ESP32 never touches the bus. Slot pins 15 and 16 feed the +5V rail. Pins 1, 26, and 27 feed ground.

**[Full breadboard wiring diagram →](/docs/compaq-wifimodem/breadboard-wiring.html)** Pin maps drawn as chip packages, every wire for both phases, and a list to tick off as you place them. Opens as its own page.

## 16C550 Wiring

The UART runs at 5V and connects straight to the slot. No level shifters on the bus side. Everything in this table is on the breadboard and works.

Pin numbers are DIP-40. The chip is a TL16C550CFN in PLCC-44, sitting in a PLCC to DIP adapter, so the DIP numbers are where the wires go.

| 16550 pin | DIP | Goes to | Notes |
|-----------|-----|---------|-------|
| D0-D7 | 1-8 | Slot 2-9 | Direct |
| A0, A1, A2 | 28, 27, 26 | Slot 18, 19, 20 | |
| CS2- | 14 | Slot 10 (SLOT CS-) | The 486c decodes the address. No decoder on the card |
| CS0, CS1 | 12, 13 | +5V | |
| RD- | 21 | Slot 12 (IOR-) | |
| WR- | 18 | Slot 11 (IOW-) | |
| RD, WR, ADS- | 22, 19, 25 | GND | Unused alternate strobes |
| MR | 35 | Slot 17 (SLOT RST) | Direct. Reset is active high. No inverter |
| XIN | 16 | Slot 21 (COMMCLK) | Direct. XOUT on 17 stays open. No oscillator |
| BAUDOUT- | 15 | RCLK, pin 9 | Transmit clock feeds the receiver. Leave this wire out and nothing is ever received. Ask me how I know |
| INTRPT | 30 | 74HCT125 pin 2 | Gate output on pin 3 goes to slot 13 |
| OUT2- | 31 | 74HCT125 pin 1 | Enables the gate, same as every PC serial card |
| DSR- | 37 | GND | Modem always ready |
| VCC, VSS | 40, 20 | +5V, GND | 100nF across them |

Slot pins 49 (IOEN-) and 14 (BUSRDY-) are not connected to anything. The original modem leaves both open and so does this.

Glue is one 74HCT125. One section gates the interrupt. The other three are tied off: inputs on pins 5, 9, and 12 to ground, enables on pins 4, 10, and 13 to +5V. Power on 14, ground on 7, 100nF across them.

### The PLCC adapter

The adapter is a "PLCC44-DIP40" programmer adapter with two jumpers marked "flash" and "51". Both go to "51". Then:

| DIP-40 leg | PLCC-44 pin |
|------------|-------------|
| 1-10 | 2-11 |
| 11-20 | 13-22 |
| 21-30 | 24-33 |
| 31-40 | 35-44 |

PLCC pins 1, 12, 23, and 34 are no-connects on the chip and get no leg. With that mapping the adapter follows the standard DIP-40 16550 pinout.

### XIN is picky

At 5V the TL16C550C wants at least 3.5V for a high on XIN. Every other input on the chip takes TTL levels. The slot's clock reads 2.4V average on a multimeter, which for a 50% duty clock means about 0 to 4.8V. Good enough, and it works wired direct. If it ever acts up, a spare 74HCT125 section will square it up: clock into pin 5, pin 4 to ground, pin 6 to XIN.

### Phase 0b stand-ins

Until the ESP32 went on, four wires held the serial side still. They are gone now.

| 16550 pin | DIP | Goes to | Why |
|-----------|-----|---------|-----|
| SOUT | 11 | SIN, pin 10 | Loopback. A terminal echoes what you type |
| CTS- | 36 | GND | |
| DCD- | 38 | GND | |
| RI- | 39 | +5V | Inactive, not floating |

With those in place the modem status register reads `B0`. Handy for proving it is this card answering instead of some other UART.

## ESP32 Wiring

Phase 1. Built, and it works. The four stand-ins came off first.

The ESP32 hangs off the UART's serial side. TTL levels, not inverted, idle high. Matches an ESP32 UART directly. No RS-232 transceiver anywhere.

Every signal going into the ESP32 passes through a 74LVC245A powered at 3.3V. Its inputs tolerate 5V and it outputs 3.3V. Not a 74HCT part at 5V. ESP32 pins are not 5V tolerant. Signals going the other way need nothing. 3.3V is a valid high for the 16550's TTL inputs.

| Signal | 16550 DIP | Through | ESP32 pin | ESP32 job | Dir |
|--------|-----------|---------|-----------|-----------|-----|
| SOUT | 11 | 74LVC245A pin 2 to 18 | GPIO16 (RX2) | UART2 RX | In |
| RTS- | 32 | 74LVC245A pin 3 to 17 | GPIO19 (D19) | UART2 CTS | In |
| DTR- | 33 | 74LVC245A pin 4 to 16 | GPIO34 (D34) | GPIO | In |
| BAUDOUT- | 15 | 74LVC245A pin 5 to 15 | GPIO35 (D35) | Pulse counter | In |
| SIN | 10 | Direct | GPIO17 (TX2) | UART2 TX | Out |
| CTS- | 36 | Direct | GPIO18 (D18) | UART2 RTS | Out |
| DCD- | 38 | Direct | GPIO27 (D27) | GPIO | Out |
| RI- | 39 | Direct | GPIO26 (D26) | GPIO | Out |
| OLED SDA | | Direct, 3.3V bus | GPIO21 (D21) | I2C | I/O |
| OLED SCL | | Direct, 3.3V bus | GPIO22 (D22) | I2C | Out |
| Speaker audio | | Capacitor, then slot pin 25 | GPIO25 (D25) | DAC | Out |

DSR- stays tied low. 11 GPIOs total, 8 for the UART side, 2 for the status display and 1 for speaker audio. UART2 leaves UART0 and the USB console free for debugging. None of these are strapping pins. 34 and 35 are input only, which is fine since both are inputs.

The board is a 30-pin ESP-WROOM-32 dev board with a CP2102, DOIT DevKit V1 layout. DCD- started out on GPIO25 and moved to GPIO27. The ESP32 only has two DAC pins, 25 and 26, and the speaker needed one.

The 74LVC245A itself:

| Pin | Goes to |
|-----|---------|
| 20 (VCC) | 3.3V from the ESP32 board, 100nF to ground. Never 5V |
| 10 (GND) | Ground |
| 1 (DIR) | 3.3V. Direction A to B |
| 19 (OE-) | Ground. Always enabled |
| 2-5 (A1-A4) | 16550 SOUT, RTS-, DTR-, BAUDOUT- |
| 18-15 (B1-B4) | The matching ESP32 inputs |
| 6-9 (A5-A8) | Ground. Unused |
| 14-11 (B5-B8) | Open |

BAUDOUT- is 16 times whatever baud rate DOS programmed. The ESP32 counts it and sets its own UART to match. Tops out at 115200 with the 1.8432 MHz clock. The same pin still feeds RCLK.

### Speaker audio

GPIO25 is the ESP32's DAC. It feeds slot pin 25, which is the system speaker's input.

On the breadboard right now it goes through a 100nF capacitor in series and nothing else. The circuit for the card is a 1K resistor from GPIO25, 47nF from there to ground, then a 1uF film or ceramic capacitor in series to pin 25. The resistor and the small capacitor take the steps out of the DAC's output. The big capacitor blocks DC in both directions.

Between sounds the firmware drives the pin low. Left floating, the wire picks up the serial lines and the speaker buzzes.

### Status display

Four wires from the OLED module. GND, 3.3V, SCL to GPIO22, SDA to GPIO21. No other parts. [More on the display](/projects/compaq-wifimodem/status-display/).

## Power

- Feed the dev board's 5V pin from slot pins 15 and 16.
- Take power and ground from the odd-numbered pins on the breakout (15, 1, 27). Their traces are twice as wide as the even ones.
- Bulk cap near the ESP32, 470uF or more. WiFi transmit bursts can exceed the slot's 350mA.
- Never plug USB into the dev board while it is powered from the slot. It backfeeds the Compaq's 5V rail.
