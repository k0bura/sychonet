---
title: "Status Display"
description: "A 128x64 OLED on two ESP32 pins shows what the modem is doing, laid out like the WiModem232 Pro's screen, with a sych0net logo at start-up"
date: 2026-12-14
---

![OLED on a small breadboard beside the Compaq 486c, showing Ready with the network name and 9600](../../../assets/images/compaq-wifimodem/23-oled-ready.jpg)
![The start-up screen: SYCH0NET in block letters, WiFi MODEM, the tagline, the firmware version and a copyright line](../../../assets/images/compaq-wifimodem/26-oled-boot-logo.jpg)

The modem has a screen. A 0.96 inch OLED on four wires. One big word for what the modem is doing, with the network name and the baud rate under it. It boots with a sych0net logo. Eight firmware versions in one day, and one feature that went in and came back out.

## The module

![Front of the OLED module, header marked GND VCC SCL SDA](../../../assets/images/compaq-wifimodem/21-oled-module-front.jpg)
![Back of the OLED module, with the I2C address jumper, the 662K regulator and the flex cable marked 3325301101](../../../assets/images/compaq-wifimodem/22-oled-module-back.jpg)

A 128x64 I2C module, the common blue board. Four pins marked GND, VCC, SCL, SDA. The address jumper sits at 0x78, which is 0x3C the way the firmware counts it. There is a 662K regulator on the back, and 4.7K resistors that I take to be the pull-ups.

I took the controller to be an SSD1306, like every other board of this pattern. The number on the flex, 3325301101, turns up nowhere. It works with a driver written for an SSD1306, so that will do.

The panel is plain blue. Not the yellow and blue kind.

| Module pin | Goes to |
|------------|---------|
| GND | Ground rail |
| VCC | 3.3V from the ESP32 board. Not +5V |
| SCL | ESP32 GPIO22 |
| SDA | ESP32 GPIO21 |

Four wires and no other parts. The module would run from 5V, but then its data lines could sit above what the ESP32's pins accept. I2C at 100 kHz.

The modem runs the same with nothing plugged in. The driver sets the display up from scratch every 5 seconds, so one that gets plugged in late just starts working. That is tested against a fake display on a PC. I have not pulled a wire on the real one yet.

## What it shows

Laid out like the WiModem232 Pro's screen. One large word in the middle. Network name bottom left, baud rate bottom right. A small line across the top. Signal strength and the IP address stay in `ATI`.

![Six screens as the firmware draws them: Looking for router, Ready, Dialing, Ringing, Connecting and Connected](../../../assets/images/compaq-wifimodem/27-display-screens.png)

| Modem is | Word | Top line |
|----------|------|----------|
| Without a saved network | No WiFi | Last command, left |
| Not joined yet | Looking for router | Last command, left |
| Idle | Ready | Last command, left |
| Playing dial tone and digits | Dialing... | Host and port, centred |
| Ringing | Ringing... | Host and port, centred |
| Playing the handshake | Connecting... | Host and port, centred |
| In a call | Connected | Host and port, with the call's length under it |
| Taking an update | Updating | |

Most of that came from a video of a WiModem232 Pro making a call. Last command small at the top left. "Dialing..." with the host across the top. "Connected" with a counter. "Ringing..." and "Connecting..." are mine, for the parts of the dial sequence the WiModem doesn't have.

The word is drawn in the largest of three sizes that fits. A name too long for its spot ends in "...".

The last command hides its password. `AT$PASS=***`. The display can be read from outside the case, and I don't want my WiFi password sitting on it.

## Coarser than the WiModem

Side by side with the WiModem232 Pro, mine is coarser. Its maker says the WiModem's screen is a full colour 160x80 TFT. More pixels, and it shades the edges of its letters. This OLED is 128x64 and every pixel is on or off.

Firmware can't close that gap. A TFT like that is SPI, so six wires in place of four, a second driver, and fonts with shading. The OLED stays.

## Modem lights

I wanted the seven lights off the front of a Hayes modem as dots on the screen. Firmware 0.8.0 drew them in a row under the word. HS, CD, OH, RD, SD, TR, MR. AA got swapped for HS, because nothing ever calls this modem.

On the real display it looked too crowded. 0.9.0 took them out again.

Real LEDs next to the screen, the way the WiModem has them, would not need more wires. An I2C port expander on a small board with the display shares its two data lines. Set aside for now.

Two things from 0.8.0 stayed. The display only gets sent what changed, so a tick of the call counter is about ten bytes instead of the whole picture. And the firmware keeps the reasons for its last six restarts in flash.

## Settings

| Command | Does |
|---------|------|
| `AT$BRIGHT=n` | 0 is off, 1 dim, 2 medium, 3 full |
| `AT$FLIP=1` | Turns the picture upside down, so the module can be mounted either way up |
| `AT$DIM=n` | After n minutes with nothing typed and no call, drop to dim. The next key brings it back. 0 never dims |

Saved the moment they are set. `AT$DIM` is there because OLED pixels fade with use, and "Ready" sits in the same spot for as long as the machine is on.

The two lower brightness levels were picked from the datasheet. I have not judged them by eye yet.

## The logo

For the first 3 seconds after every start the display shows a logo in place of the status. The WiModem shows one, so this does too.

It is this site's banner cut down to 128 by 64. SYCH0NET in block letters with a half-lit shadow. A rule that fades out at both ends. "WiFi MODEM". The tagline in letters 5 pixels high, which is about as small as letters get. The firmware writes its version and a copyright line underneath.

The site is amber. This panel is blue. Close enough.

It doubles as proof of a restart. If the logo shows, the modem did restart, which is handy after an update.

`ATI` got a signature too. The five-line k0bura block from the bottom of the [about page](/about/). The portrait above it didn't make it. 55 lines by 80 columns is more than two screens of a DOS terminal, and at half size the face is gone.

## How it's built

- **One file draws, one file sends.** The drawing code touches no hardware, so the same code runs on a PC and writes the screens to picture files. The six screens above came out of that.
- **The display has its own task.** The main loop hands it the newest status and never waits for it.
- **The fonts are the X11 Helvetica bitmaps.** Bold at 18, 14 and 10 pixels, plain at 8. A script turns them into a header.
- **The logo is drawn by a script.** Change the script, run it again.

## Things that turned up by using it

**1200 baud.** After one power-on the corner said 1200 where I expected 9600. Not a bug. The modem has no saved baud rate. It follows whatever divisor the PC has in the 16550, and at that moment COM1 was sitting at 1200 with no terminal running. Open the port at 9600 and it says 9600.

**The address that stayed.** After a call ended, the top left still showed `ATDT` and the address, because that was the last command. Fixed in 0.11.2. A dial command is never the "last command" on the display.

**The update that didn't come back.** The 0.7.0 update reported success. The modem left the network and never rejoined, with the display frozen on "Updating". Switching the 486c off and on brought it back, running 0.7.0. I don't know why. The restart reason was gone with the power cycle. Six updates since then, and each time it was back on the network in 5 or 6 seconds. That is where the restart history in flash came from. Next time there will be evidence.

## Where it goes

Inside the machine. The first plan had it outside on a cable, plugged into a jack in the phone jack opening. Now it gets glued into a cut-out in the side plastic of the case, near the card, on about 10 cm of four-wire cable.

That retires the RJ12 jack, the ESD diodes, and the worry about somebody plugging a phone line into it.

Cutting the case can't be undone. So the position, the room behind the plastic, and the cable's route all get settled first. The connector on the card isn't picked yet. A plain header takes jumper wires, which can go on backwards and can work loose in a machine that gets carried around. A keyed JST-XH does neither.

## Not tried yet

- The three brightness levels, by eye.
- `AT$FLIP` and `AT$DIM`.
- Pulling the display during a call.
- A ZMODEM transfer with the display attached.
