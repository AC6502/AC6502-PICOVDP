AC6502-PICOVDP
==============

![An AC6502 ACE booting BIOS 2.0 on AC6502-PICOVDP, captured from the card's VGA output](docs/results/phase-14/shots/bios-2.0-ok-capture.png)

*An ACE booting BIOS 2.0 on AC6502-PICOVDP, captured from the card's VGA output.*

AC6502-PICOVDP is new firmware for the [PICO9918 PRO](https://github.com/visrealm/pico9918) v2.0 video card. It turns
the card into a video chip made for the AC6502 computers: 256 colors, two scrolling layers and 64 sprites, while
programs written for the TMS9918A video chip still run.

**[Website](https://ac6502.org/ace)** · **[Docs](https://docs.ac6502.org/picovdp)** · **[Download](https://github.com/AC6502/AC6502-PICOVDP/releases/latest)**

What it does
------------

The PICO9918 PRO is built to stand in for a TMS9918A, the video chip of the
TI-99/4A, the MSX and the ColecoVision, and its stock firmware copies that chip
faithfully. AC6502-PICOVDP keeps the TMS9918A's way of talking to the processor,
so software written for the TMS9918A's text mode still runs, and spends the rest
of the card's power on things the TMS9918A could never do: 256 colors on screen,
two scrolling layers, 64 sprites and 64 KB of video memory.

| | TMS9918A, and the stock PICO9918 | AC6502-PICOVDP |
|---|---|---|
| Display modes | Text, Graphics I, Graphics II, Multicolor | Text, Compact, Graphics and Full, plus a legacy mode for Graphics I programs |
| Resolution | 256 × 192 | up to 320 × 240, shown at 640 × 480 VGA |
| Tile layers | 1 | 2, each scrolled on its own |
| Bits per tile pixel | 1 | 1, 2, 4 or 8, chosen per layer |
| Colors on screen | 15, plus transparent | 256, from 4096 |
| Palette | fixed | 256 entries, set by the program |
| Sprites | 32, 4 on a line, 1 color each | 64, up to 32 on a line, up to 255 colors each, flipped either way |
| Scrolling | none | hardware, per layer, a pixel at a time |
| Interrupts | vertical blank | vertical blank, a chosen scanline, sprite overflow, sprite collision |
| Video memory | 16 KB | 64 KB |
| Time between accesses | about 8 µs | none needed: a 2 MHz 6502 at full speed is fine |
| Ports | 2 | 4: two independent pairs, so an interrupt handler can use the card without disturbing the main program |
| Character set | loaded by the program | built in: the AC6502's 6 × 8 font is in video memory at reset |

The card answers in the AC6502's I/O slot 8, at `$9C00`–`$9C03`. A program
written for a TMS9918A uses `$9C00` and `$9C01` exactly as before; the second
pair, `$9C02` and `$9C03`, is a complete copy of the first.

These are pictures from the card's VGA output, captured while an ACE ran the
VDP Modes and VDP Layers sample cartridges: text mode with a color pair for
every character, Full mode's 320 × 240 at 8 bits a pixel, and two layers and
sprites scrolling over each other.

<p>
<img src="docs/results/phase-14/shots/vdp-modes-text-capture-half.png" width="32%" alt="Text mode: 40 × 24 characters, each with its own colors">
<img src="docs/results/phase-14/shots/vdp-modes-full-capture-half.png" width="32%" alt="Full mode: 320 × 240, 256 colors">
<img src="docs/results/phase-14/shots/vdp-layers-parallax-capture-half.png" width="32%" alt="Two layers and sprites scrolling at different speeds">
</p>

Status
------

**Version 1.0.0 is released and tested in a real machine.** The firmware image
is on the [v1.0.0 release page](https://github.com/AC6502/AC6502-PICOVDP/releases/tag/v1.0.0).
It implements SPEC.md draft 0.5.

In an AC6502 ACE, at both 1 MHz and 2 MHz:

- BIOS 1.6, written for the TMS9918A, boots to BASIC with no change, and the
  AC6502 Documentation's first graphics sample, also written for the
  TMS9918A, draws what it drew there.
- BIOS 2.0, written for this card, finds it, boots, and scrolls the screen in
  hardware.
- The VDP Modes and VDP Layers cartridges match their reference pictures with
  no pixel of the card's output wrong.
- The ACE's 6502 made over 7 million of its fastest possible accesses to the
  card in a run, 2 µs apart at 2 MHz, and none was wrong.

How the card was tested, on the desktop, on a test bench and in the ACE, is in
[docs/CONTRIBUTING.md](docs/CONTRIBUTING.md#checks).

What you need
-------------

- **A PICO9918 PRO v2.0.** It uses an RP2354A (an RP2350 with 2 MB of flash
  built in). The earlier PICO9918 boards, v1.0 to v1.3, use an RP2040 and can't
  run this firmware: [SPEC.md §2](SPEC.md#2-target-hardware) explains why.
- **An AC6502 to put it in.** The [ACE](https://github.com/AC6502/AC6502-ACE)
  uses it as its standard video card. A [COB](https://github.com/AC6502/AC6502-COB)
  with a VGA Card, or a [VCS](https://github.com/AC6502/AC6502-VCS) with an
  Output Board, can carry it too. Each machine's repository says what its
  board needs.
- **A VGA monitor.** The firmware drives VGA at 640 × 480, through the PRO's
  VGA dongle.
- **[`picotool`](https://github.com/raspberrypi/picotool)** 2.x, to flash it.

The [AC6502-EMULATOR](https://github.com/AC6502/AC6502-EMULATOR) runs the same
card in software, on the desktop and in the browser: choose AC6502-PICOVDP under
Settings → VIDEO CARD. You can try programs there before you have the hardware.

Installing it
-------------

The [release notes](https://github.com/AC6502/AC6502-PICOVDP/releases/tag/v1.0.0)
have the full steps and the image's checksum, and the ACE's
[firmware notes](https://github.com/AC6502/AC6502-ACE/tree/main/Firmware) have
the same steps for an ACE. In short:

1. **Fit the `MDE1` pin.** Solder one 0.1″ header pin into the PRO's bare
   `MDE1` pad. Without it, the second port pair, `$9C02` and `$9C03`, can't be
   reached.
2. **Check the interrupt line.** The PRO drives its `/INT` pin both high and
   low, so it must reach the machine's shared `IRQB` line through a diode
   (a BAT85, cathode toward the card). Without the diode, the keyboard and
   serial input stop working. The machine's repository says whether its board
   has the diode or needs one fitted.
3. **Back up the stock firmware**, if you may want it again: hold BOOT while
   connecting the PRO's USB-C, then run `picotool save -a stock.bin`.
4. **Flash the release:** hold BOOT while connecting USB-C, then run
   `picotool load -v -x -f picovdp-v1.0.0.uf2`. The release build has no USB
   connection of its own, so every later update needs the BOOT button again.
5. **Check it from BASIC.** On BIOS 2.x the boot screen's list of hardware
   ends in `VDP`, and `PRINT VSTAT(4);VSTAT(5);VSTAT(6)` prints `172 16 191`.

BIOS 1.x boots on the card unchanged, treating it as a TMS9918A. BIOS 2.x, from
[AC6502-BIOS](https://github.com/AC6502/AC6502-BIOS), is written for this card:
it uses the built-in font and hardware scrolling, and its BASIC adds `SCREEN`,
`SPRITE`, `SCROLL`, `LAYER` and `PALETTE` for the new modes.

Programming it
--------------

- **[SPEC.md](SPEC.md)** is the complete description of the card: registers,
  modes, sprites, palette, interrupts, timing, how a program detects the card,
  and the reasons behind each decision. It is also rendered as
  a printable datasheet, [docs/SPEC.html](docs/SPEC.html), saved as
  [docs/SPEC.pdf](docs/SPEC.pdf).
- **The [AC6502 Documentation](https://docs.ac6502.org/)** teaches
  the card step by step, starting from the text screen, in its chapters on
  [the screen](https://docs.ac6502.org/assembly/video) and
  [the graphics modes](https://docs.ac6502.org/assembly/graphics). It also has
  [the whole card](https://docs.ac6502.org/picovdp): its memory, colors and
  timing in pictures, and every register bit by bit.
- **AC6502-EMULATOR's [docs/MIGRATING.md](https://github.com/AC6502/AC6502-EMULATOR/blob/main/docs/MIGRATING.md)**
  covers moving a TMS9918A program to this card.
- **The emulator's [VDP Modes](https://github.com/AC6502/AC6502-EMULATOR/tree/main/samples/vdp-modes)
  and [VDP Layers](https://github.com/AC6502/AC6502-EMULATOR/tree/main/samples/vdp-layers)
  cartridges** are working assembly examples: one cycles through the four
  display modes, the other scrolls two layers past sprites.

More in this repository
-----------------------

- **[docs/CONTRIBUTING.md](docs/CONTRIBUTING.md):** building the firmware from source, the repository's layout, and
  how the card was tested and its tests are run.
- **[DESIGN.md](DESIGN.md):** the rules the project follows, the architecture, the reference tests and the bench.
- **[docs/BENCH.md](docs/BENCH.md)**, **[docs/TRACE.md](docs/TRACE.md)** and **[docs/DEBUGLINK.md](docs/DEBUGLINK.md):**
  the test bench, the format of the recorded port accesses, and the debug build's USB link.
- **[docs/results/](docs/results/):** what each stage of the project measured and checked.

AC6502 is a family of five 65C02 computers: see [ac6502.org](https://ac6502.org).

Credits
-------

The PICO9918 and PICO9918 PRO, and the pico9918 firmware they ship with, are
by Troy Schrapel ([visrealm/pico9918](https://github.com/visrealm/pico9918)).
AC6502-PICOVDP reuses pico9918's VGA driver and its bus PIO program, under its
MIT license; [THIRD_PARTY.md](THIRD_PARTY.md) lists every file taken and what
was changed.

License
-------

MIT — see [LICENSE](LICENSE). Third-party code is listed in
[THIRD_PARTY.md](THIRD_PARTY.md).
