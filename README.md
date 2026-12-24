# NetTerm for the Analogue Pocket

A **serial terminal** core: ANSI / VT100 on an 80 x 24 screen, over a 3.3 V
serial line on the **link port** or the **cartridge slot**. Type on a USB
keyboard in the Dock, or on the **on-screen keyboard** with the Pocket's own
buttons.

![the screen, from the simulation](docs/sim-frame.png)

*(From the simulation: the banner, keys typed on a Dock keyboard and echoed
back through a serial loopback, and the on-screen keyboard open.)*

**Status: 0.2.0** (docs/DESIGN.md). Works on a Pocket: the screen, the Dock
keyboard, the on-screen keyboard, the menu, local echo; the serial line on the
link port, both ways, with a PC terminal (pySerial's miniterm) through a 3.3 V
USB-serial adapter; and Mode FujiNet Modem through fujinet-pc on that line,
dialling a Telnet BBS (2026-11-21). The cartridge slot works the same way:
0.5.0 in Mode FujiNet Modem dialled a BBS from its BBS list and got
`CONNECT`, through a GBA cartridge breakout board and an FT2232H to
fujinet-pc (2026-12-24).

## What it talks to

Anything with a **3.3 V TTL serial** line (8N1, 300 to 921,600 baud, no flow
control):
- a USB-serial adapter (3.3 V) to a computer, for a shell or a BBS client;
- a WiFi modem (an ESP8266 / ESP32 running Zimodem or similar): `ATDT
  host:port` dials a Telnet BBS;
- a Raspberry Pi's or a router's serial console.

Real RS-232 (+-12 V) needs a level shifter (a MAX3232 board) in between.
For a **5 V TTL** device, put a level shifter on its TX line too: what voltage
the Pocket's ports tolerate isn't documented.

**Wiring** (the device's TX to the Pocket's RX, and the reverse; ground to
ground; leave the power pins unconnected):

| Port | Pocket TX (to the device's RX) | Pocket RX (from the device's TX) | Ground |
|---|---|---|---|
| Link port | SO, pin 2 | SI, pin 3 | pin 6 |
| Cartridge slot | pin 5 (GBA /CS) | pin 31 (GBA /REQ) | pin 32 |

The link port is the easy one undocked (a cut link cable); in the Dock the
link port is covered, so use the cartridge slot (a breakout cartridge, or the
FujiNet Pocket cartridge, `fujinet-hardware-analogue-pocket`[WIP]).

### Making a cartridge-slot adapter

What works on a Pocket (2026-12-24). It needs:

- A **GBA cartridge breakout board** that brings out pins 5, 31 and 32. The contacts, and any parts
  on the board, face the Pocket's back.
- A **USB serial adapter with 3.3 V logic**: an FT2232H was used (and an FT232H on the link port). Not
  a 5 V one, and not RS-232 (+-12 V).
- **Two resistors:** about 330 ohm for pin 5, 330 ohm to 1 k for pin 31.
- A **multimeter**.

**Wiring:**

| Slot pin | GBA name | Game Boy name | To the adapter |
|---|---|---|---|
| 5 | /CS | /CS | **RX**, through the resistor (the Pocket sends) |
| 31 | /REQ (IRQ) | VIN | **TX**, through the resistor (the Pocket receives) |
| 32 | GND | GND | **GND** |
| 1 | VCC | VCC | nothing: the adapter is powered by USB |

- **Easy mistakes:** pin 30 (/CS2, or /RST) is right beside pin 31, and /CS2 is not /CS.
- **On an FT2232H or FT232H:** TX is the channel's pin 0 and RX its pin 1 (AD0 and AD1; on an
  FT2232H's channel B, BD0 and BD1).

**Check first:**

1. **The voltage switch.** The slot has a switch at one end that a GB or GBC cartridge presses, and
   that puts the slot at 5 V. The adapter must not touch it. If you make your own board or shell, keep
   the corner on that side GBA-shaped, clear for the first 10 mm up from the case's bottom edge
   (measured on a Pocket), with a little more for safety.
2. **Pin numbers.** With the Pocket off, pin 32 has continuity to the Pocket's ground (the link port's
   metal shell). With the core running, pin 1 reads 3.3 V. If it reads 5 V, stop: the switch is
   pressed.

**Power order.** The adapter's TX idles high and would feed an unpowered Pocket through pin 31. Start
the core first and then plug in the adapter's USB; unplug the USB before turning the Pocket off.

**Test it in this order**, with Port set to Cartridge and Speed to 115200:

1. **Loopback, no adapter:** one resistor (330 ohm to 1 k) from pin 5 to pin 31, Mode Serial. What
   you type comes back, and the line check's `T`, `R` and `S` count up together.
2. **A PC terminal:** take the loopback resistor off, wire the adapter and open its port at 115,200
   8N1 (pySerial: `python -m serial.tools.miniterm COM9 115200`). Type both ways. The line check's
   `C` reads 1 at rest.
3. **A FujiNet:** close the terminal, start fujinet-pc's RS232 build on that port (`fnconfig.ini`:
   `[BOIP] enabled=0`, and `[Serial] port=` and `baud=115200`), and set Mode to FujiNet Modem. Dial
   with `ATDT host:port` or from the BBS list; expect `CONNECT`.

On Windows, fujinet-pc needs the long form of a port above COM9: `port=\\.\COM11`. Plain `COM11`
fails with `Failed to open serial port, error: 2`.

## Install

1. Download the latest development build:
   <https://github.com/Miasmark/openfpga-netterm/releases/tag/dev>.
2. Unzip it and copy `Cores` and `Platforms` to the root of the SD card.
3. Run **NetTerm** from the openFPGA cores list. Nothing has to be loaded.
4. Optional, for the BBS list (below): copy `syncterm.lst` to the SD card's
   `Assets/netterm/common/`.

## Using it

**FujiNet Modem** (0.2): a FujiNet running its RS232 firmware (a FujiNet
device, or fujinet-pc on a computer) has a Hayes-style modem for the bytes
that come outside its FujiBus frames. Set Mode to FujiNet Modem, then type
`ATDT host:port` and Enter (port 23 if left out) to reach a Telnet BBS:
- In the command state NetTerm edits the line itself and sends it in one
  burst on Enter: the modem takes each burst as one whole command.
- The modem answers nothing in the command state (not even `OK`); a good dial
  prints `CONNECT` after a moment, and the status line shows `MODEM:ON`.
  From then on keys go straight to the BBS.
- `NO CARRIER` (the far end hangs up) returns to the command state.
- If a dial is accepted (fujinet-pc's log shows it connecting) but nothing
  comes back and the far end hangs up after a minute or two, check the wire
  from the FujiNet's TX to the Pocket's RX first (the line check's R should
  count up after a dial), then try another BBS.
- The modem needs WiFi set up in the FujiNet (its web page, or CONFIG).


**The menu** (the core's settings, kept between sessions):

| Setting | Values |
|---|---|
| Mode | Serial; FujiNet Modem (below) |
| Port | Auto (the line that last started a byte), Link port, Cartridge; Loopback test (TX straight back to RX inside the core: no wires) |
| Speed | 300 to 921,600 baud (115,200 by default) |
| Local Echo | Off / On: what you type shows as typed (Enter starts a new line, Backspace erases) |
| Enter Sends | CR / CR LF / LF |
| Backspace Sends | DEL (127) / BS (8) |
| Reset | restarts the terminal |

**Address book** (0.4): Start (or Alt+D on the Dock keyboard) opens it over
the terminal. Up / Down choose; Enter (A) dials (`ATDT address`, one burst);
Space (Y) edits; Tab (L) adds; Delete removes; Esc (X) or Backspace (B)
closes. Editing: type the name and the address (`host` or `host:port`), Up /
Down or Tab between them, Enter on the address saves, an empty address
removes the entry, Esc cancels. Up to 30 entries, kept in the core's save
file (`Saves/netterm/common/addressbook.sav`), which the Pocket writes when
the core is quit.

**BBS list** (0.5): the Telnet BBS Guide's monthly list, browsed and dialled
from the address book.
- Download the list at <https://www.telnetbbsguide.com/lists/download-list/>
  (`ibbsMMYY.zip`) and copy the `syncterm.lst` from it to the SD card's
  `Assets/netterm/common/`. Any SyncTERM dialing directory works the same way.
  Each month, copy the new one over it.
- In the address book, Right opens the list. NetTerm reads the file the first
  time (a second or two) and keeps the Telnet entries (about 1,070 in the
  November 2026 list; the SSH ones can't be reached through the modem and are
  left out).
- Up / Down; Left / Right or Page Up / Page Down a page; Home / End; a letter
  or digit on the keyboard jumps to the next name starting with it.
- Enter (A) dials. Space (Y) copies the entry into the address book (the name
  cut to 23 characters). Esc (X) or Backspace (B) goes back to the book.
- The core's menu has **BBS List** to pick another `.lst` file; the list is
  read again the next time it is opened.

**Scrollback** (0.3): the last 200 lines that scrolled off the top. Shift +
Page Up / Page Down a page, Shift + Up / Down a line, Shift + Home the oldest,
Shift + End back to the live screen; on the Pocket's buttons, hold R and use
the D-pad (up / down a line, left / right a page). The status line shows how
far back (`BACK 12 OF 200`). Any other key returns to the live screen and is
sent; while looking back, what arrives waits in the 1 KiB serial buffer, and
the view snaps back to live if that fills past 768 bytes.

**A USB keyboard in the Dock:** a US layout; Shift, Ctrl; the arrows, Home,
End, Page Up / Down, Insert, Delete and F1-F12 send VT100 / xterm sequences.
Keys repeat after half a second.

**The Pocket's buttons** (or a controller in the Dock, as player 1):

| | On-screen keyboard closed | Open |
|---|---|---|
| D-pad | the arrow keys | move |
| A | Enter | type the key |
| B | Backspace | Backspace |
| Y | Space | Space |
| X | Esc | Shift, once |
| L | Tab | Ctrl, once |
| R | held + D-pad: scrollback | Shift lock |
| Select | open | close |
| Start | the address book | the address book |

**The screen:** rows 1-24 are the terminal; row 25 is the status line (port,
speed, echo); rows 26-30 hold the on-screen keyboard.

**The line check** (0.1.2, the bottom row while the on-screen keyboard is
closed): `T` bytes handed to the port, `X` bytes the transmitter started, `R` bytes received, `S` start bits seen, `F` bytes
dropped for a bad stop bit (a speed mismatch), all hex; then `L` and `C`, the
levels of the link port's SI and the cartridge's pin 31 (1 = high, a line at
rest). A loopback (SO joined to SI) should count T, R and S up together.

**The terminal:** VT100 / ANSI-BBS: cursor moves, erases, insert / delete,
scroll regions, 16 colours (SGR), saved cursor, and the replies to "where is
the cursor" (ESC [6n) and "what are you" (ESC [c) that BBSs ask. Characters
are code page 437, so BBS line and block art draws.

## Build

GitHub Actions builds every push:
1. `firmware/build.sh`: the firmware (clang and lld, RV32IM), into
   `src/fpga/core/firmware.hex`, the CPU's RAM image;
2. `tools/gen_pll.sh`: the PLL, in the `raetro/quartus:21.1` image;
3. Quartus compiles the core;
4. `tools/package.sh`: the SD card zip, published as the `dev` pre-release.

**Simulation:** `sim/run.sh` (Verilator 5, clang / lld, Python's PIL) runs the
whole core, CPU and firmware included, and writes `sim/work/frame.png`.
`NT_LIST=path/syncterm.lst sim/run.sh 1.7` also models the Pocket's side of
the BBS list's reads (target command 0x0180) and opens the list.

## Files

| Path | What |
|---|---|
| `docs/DESIGN.md` | How it works, and the milestones. |
| `src/fpga/core/nt_soc.sv` | The system: CPU, RAM, screen RAM, MMIO, the controllers' crossing. |
| `src/fpga/core/nt_uart.sv`, `nt_video.sv` | The serial port; the text video. |
| `src/fpga/core/nt_save_ram.sv` | The save slot's RAM (the address book), also the BBS list's 4 KiB window. |
| `src/fpga/core/core_top.v` | The APF top level: pins, PLL, settings, reset. |
| `firmware/` | The C firmware: `term.c` the terminal, `keys.c` the keyboards, `main.c` the loop, `scrollback.c`, `book.c` the address book, `list.c` the BBS list. |
| `tools/gen_font.py` | The code page 437 font, from font8x8. |
| `tools/gen_platform_image.py` | The platform image (a video terminal, `dist/Platforms/_images/netterm.bin`; preview `docs/platform-image.png`). |
| `dist/` | The core's JSON files and platform. |

## License

MIT for this project's own files (`LICENSE`); PicoRV32 is ISC, the font
public domain, Analogue's framework files under the APF license
(`THIRD_PARTY_NOTICES.md`).
