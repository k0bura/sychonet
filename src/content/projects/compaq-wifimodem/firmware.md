---
title: "Modem Firmware"
description: "Phases 2 and 3: the ESP32 becomes a Hayes modem. WiFi setup by AT command, ATDT to a TCP host, a dial sequence with tones and a recorded handshake through the Compaq's speaker, Telnet, and a phone book"
date: 2026-12-11
---

![Dreamline BBS login screen on the Compaq 486c, in colour, dialed through the WiFi modem](../../../assets/images/compaq-wifimodem/25-bbs-dreamline.jpg)
![ATI status page on the 486c, with the k0bura signature above the firmware version, WiFi signal and serial speed](../../../assets/images/compaq-wifimodem/24-ati-signature.jpg)

The 486c dials out! Type `ATDT` and a host name in Telemate. Dial tone, touch tones, a ring, and nine seconds of handshake screech come out of the Compaq's own speaker. Then `CONNECT` and a BBS login screen, in colour. The modem is still a breadboard.

## Not Zimodem

The plan was to flash Zimodem first. An existing ESP32 modem firmware, a quick win, proof that the hardware works.

Then I read its source. No speaker output and no dial delay. `DEFAULT_PIN_SND` is defined for every board and never used. `ATM` is accepted and ignored. `ATD` answers the moment the TCP connection opens.

I wanted the sounds, and I wanted the wait before `CONNECT`. So the firmware is my own. An Arduino sketch, in [the repository](https://github.com/k0bura/compaq-wifimodem) under `firmware/wifimodem/`.

## Phase 2: a WiFi bridge

First version, 2026-12-09. Enough to make a call.

| Command | Does |
|---------|------|
| `AT$SSID=name`, `AT$PASS=password` | Join a WiFi network. Saved in flash |
| `ATDT host:port` | Open a TCP connection. Port 23 if left off |
| `+++` | Back to command mode, with a second of silence either side. The call stays up |
| `ATO`, `ATH` | Back to the call. Hang up |
| `ATI` | WiFi state, IP address, signal, serial rate, the call, and why the modem last restarted |

Baud tracking and RTS/CTS flow control carry over from the [Phase 1 sketch](/projects/compaq-wifimodem/serial-link/) and are always on. DCD- follows the call. Dropping DTR hangs up.

It joined WiFi, dialed a TCP host, escaped with `+++`, went back with `ATO`, and hung up. All from slot power with WiFi on. The first attempt to join failed because I mistyped the network name.

`ATI` said "Last restart: power on". That line is the power test Phase 1 left open. If WiFi had dragged the 5V rail down far enough to reset the ESP32, it would say "brownout".

## Updates over WiFi

USB can't go near the board while it is in the machine. So `AT$OTA=password` lets the modem take new firmware over WiFi. It is off until a password is set.

arduino-cli's network upload never found the modem. The ESP32 core's own `espota.py` did. That tool also likes to report failure after the modem has taken the update and restarted, so check `ATI` before sending it again.

Builds go in over WiFi now, with the board in the machine.

## A weak link

Updates kept getting rejected. Pings from the LAN took 100 to 470 ms and up to half of them were lost. Three things fixed it:

- **WiFi power saving off.**
- **Transmit power up.** I had it at 11 dBm to stay inside the slot's 350mA. Raised it to the maximum, 19.5 dBm.
- **Join the strongest access point.** Several of mine share one network name. The default joins the first one it finds, which was a weaker one on channel 1.

Pings take about 11 ms now and none are lost.

Full power brings the brownout question back. A 512 KB stream of numbered text lines from a host on the LAN arrived complete and in order, with no brownout restart. What I don't know is whether the rail holds over a long session.

## The speaker buzzed

With GPIO25 wired straight to pin 25, the speaker buzzed quietly whenever text arrived. The pin was floating between sounds, and the wire to the slot was picking up the serial lines next to it.

The fix is in firmware. When no sound is playing the pin is driven low. The DAC is only powered during a call attempt, and the output ramps over 40 ms so switching it doesn't thump.

## Phase 3: dialing

A real modem takes several seconds between `ATD` and `CONNECT`, and DOS dialing software expects that. So this one takes them too, and plays the sounds that go with it.

| Step | Sound | How long |
|------|-------|----------|
| Off hook | Dial tone | 2 s |
| Dial | One touch-tone pair per character, 11 at most | 95 ms on, 95 ms off |
| Ringing | Ringback | At least one ring |
| Answer | Recorded handshake | 8.8 s |
| Connected | Speaker off, DCD- on, `CONNECT` | |

About 16 seconds for a host that answers.

- **The digits are the host name.** The first 11 characters. Digits as themselves, letters as on a phone keypad, a dot is `*`, a colon is `#`. So every BBS has its own tune.
- **`ATM0` mutes it and keeps every delay.** The timing doesn't depend on the speaker. `ATS50=1` skips the whole sequence and connects at once.
- **Any key cancels.** `NO CARRIER`, like a Hayes modem. Terminal programs count on that for their abort key.
- **`ATDP` pulse dials.** Clicks instead of tones.
- **Failures sound right.** A name that doesn't resolve gets `NO ANSWER` after the first ring. A refused connection gets `NO CARRIER` after the handshake noise, like a handshake that failed. No WiFi is `NO DIALTONE`, and no dial tone plays.

## The sounds

All of it comes out of the ESP32's 8-bit DAC on GPIO25, into slot pin 25, and out of the Compaq's speaker.

The tones are synthesized. Dial tone is 350 and 440 Hz. Ringback is 440 and 480. The digits are the standard touch-tone pairs. It is a DAC and not a PWM pin because two sine waves added together are not a square wave.

The handshake is a recording. The 9600 bps connect sound from [mecparts/RetroWiFiModem](https://github.com/mecparts/RetroWiFiModem), 8.8 seconds, held in flash at 8 kHz and 8 bits. 71 KB. That project is GPL-3.0, so that one file is not covered by my repository's public domain dedication.

The DAC is fed by its own task, so the sound doesn't stutter while the connection is being opened. The sound code also builds on a PC with the DAC swapped for a stand-in. That is how the tones got checked before the speaker made any noise. The dial tone has 350 and 440 Hz in it and nothing else.

On the breadboard the filter still isn't fitted. There is a 100nF capacitor in series and that's it. It works anyway.

## The BBS that gave up on me

The first build opened the TCP connection at `ATD` and played the handshake after. I dialed 20forbeers.com:1337, a Mystic board. No colour, and the wrong characters.

A BBS starts talking the moment it is connected. Many of them ask the terminal "do you do ANSI?" with an `ESC[6n` and only wait a few seconds for the answer. My modem was sitting on the open connection playing nine seconds of screech. The board gave up and fell back to plain text.

Two fixes:

- **Connect late.** The host name gets looked up in the background when `ATD` arrives. The TCP connection opens half a second before the handshake sound ends.
- **Speak Telnet.** The modem answers the far end's option negotiation itself and passes only data to the PC. It says the terminal is `ANSI`, 80 by 24, binary both ways. `ATS52=0` goes back to raw TCP.

With both, 20forbeers shows up in colour with the right characters!

## The rest of the command set

| Command | Does |
|---------|------|
| `ATDL`, `A/` | Redial. Repeat the last command line |
| `ATM0`, `ATM1`, `ATL0` to `ATL3` | Speaker off or on. Volume |
| `ATE`, `ATQ`, `ATV`, `ATX` | Echo, quiet, numeric result codes, bare `CONNECT` |
| `ATSn=v`, `ATSn?` | S registers. S6, S7, S8 and S11 do what they do on a Hayes |
| `AT&W`, `ATZ`, `AT&F`, `AT&V` | Save settings, reload them, factory settings, show them |
| `AT&Zn=host:port`, `ATDS=n` | Store a host in a slot. Dial it |
| `AT$PB=5551212,host:port` | Phone book. Dialing 555-1212 calls the host |
| `AT$SCAN`, `AT$JOIN=n,password` | List the networks in range. Join one by its number |
| `ATI`, `ATI1`, `ATI2`, `ATI3` | Status, settings, hardware, call times |
| `AT$HELP` | The list |

The phone book is there so a DOS dialing directory can hold telephone numbers, the way it was meant to. The tones that play are those of the number typed.

The stored slots came from my DOS software. It sends `AT&Z?` as its modem init string, and the firmware was answering `ERROR`.

The status pages follow the WiModem232 Pro's. The firmware has a version number now, shown by `ATI`, and it signs its work.

## Not tried yet

- The phone book and `AT$HELP` on the machine.
- Saved settings across a power cycle.
- The failure paths. A port nothing listens on, a name that doesn't exist.
- Dialing from a dialing directory in Telix or Procomm, with its abort key and redial.
- A binary ZMODEM download.
- One odd one. A dial that only worked with a space after `ATDT`. I found nothing in the code that explains it and have not retested.

Incoming calls are out of scope. Nothing ever calls this modem. No auto-answer, RI- stays quiet, and `ATA` says `NO CARRIER`.

## Next

A [status display](/projects/compaq-wifimodem/status-display/), so I can see what the modem is doing without typing `ATI`.
