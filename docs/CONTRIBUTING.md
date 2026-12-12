# Contributing

For anyone changing this repository's files. To install the released firmware, the [README](../README.md) is all you
need.

## What you need

On macOS: the Arm GNU Toolchain (`brew install --cask gcc-arm-embedded`), CMake 3.25 or later, Ninja, `picotool` 2.x,
Node 22 or later, and PlatformIO for the Nano harness.

```sh
git clone https://github.com/AC6502/AC6502-PICOVDP.git
cd AC6502-PICOVDP
git submodule update --init
git -C external/pico-sdk submodule update --init lib/tinyusb
npm install --prefix tools            # serialport, for the tools that talk to the board, the Nano and the ACE
```

Only TinyUSB is needed from the SDK's own submodules. Don't initialize the rest, and don't clone with `--recursive`.

Several checks need other repositories checked out beside this one:
[AC6502-EMULATOR](https://github.com/AC6502/AC6502-EMULATOR) at `../AC6502-EMULATOR` (or wherever `PICOVDP_EMULATOR`
points), and [AC6502-BIOS](https://github.com/AC6502/AC6502-BIOS) at `../AC6502-BIOS` (or `PICOVDP_BIOS`) for the
font's full check.

The repository is laid out like this:

| Path | Holds |
|---|---|
| `SPEC.md` | The specification. AC6502-EMULATOR's `docs/VDP-SPEC.md` is a byte-identical copy, checked by `tools/check-spec.mjs` |
| `core/` | Portable C11: everything SPEC.md describes, with no hardware. `vdp.h` is the card; `vdp_debug.h` inspects it |
| `firmware/` | RP2350 only: `main.c`; `renderer.c`, the card on two cores; `vga/`, pico9918's VGA driver cut down to 640 × 480; `bus.pio` and `bus.c`, the four ports on the pins; `fault.c`, fault records, the watchdog and safe mode; and, in debug builds, `link.c`, `inject.c`, `scenes.c` and `profile.c` |
| `host/node/` | The core as a Node-API addon, with `Video.cjs` presenting it as the emulator's `Video` |
| `host/replay/` | `vdp-replay`: replays a trace into the core in pure C and checks each picture against its golden |
| `host/scene/` | `vdp-scene`: draws the firmware's worst-case test scenes on the desktop, the reference for the board's snapshots |
| `fonts/` | `cp437-6x8.bin`, the card's built-in font (SPEC §7), from AC6502-BIOS v1.6. Checked by `tools/font.mjs` |
| `picovdp-default.*` | The default palette (SPEC §11) as GIMP and JASC palettes, and a reference image |
| `tests/unit/` | C unit tests, run by CTest |
| `tests/oracle/` | The emulator's goldens and traces, pinned. Written by `tools/sync-oracle.mjs` only |
| `tests/bench/` | Port conformance scripts for the Nano, played by `vdpctl conformance` |
| `tests/machine/` | The programs run on an ACE in the final test, as `.prg` files: the detection probe, the bus test, the sample cartridges from RAM and `graphics-1.asm`. Built by `make -C tests/machine`, run by `acectl` |
| `tools/` | Node ESM tools: `vdpctl`, `acectl`, `sync-oracle`, `replay`, `card`, `fuzz`, `font` and `check-spec` |
| `bench/nano/` | The Arduino Nano bus harness (PlatformIO) |
| `bench/hardware/` | The bench's schematic |
| `bench/cards/` | Test pictures this repository draws itself, for the capture card to score. Written by `tools/card.mjs` |
| `spike/` | The timing experiment from the start of the project, kept for reference |
| `external/pico-sdk` | pico-sdk 2.1.1, as a submodule |

[DESIGN.md](../DESIGN.md) explains the architecture behind it and the rules the project follows.

## Changing the card's behavior

1. **Change SPEC.md first.** SPEC.md is the specification, and AC6502-EMULATOR's `Video.ts` is the reference
   implementation. Where the two disagree, one of them is wrong, and the spec decides which. Don't build in a
   behavior the spec doesn't state: if a fix is such a behavior, the spec change is part of the fix.
2. **Change the emulator to match**, in AC6502-EMULATOR, under its own
   [contributor guide](https://github.com/AC6502/AC6502-EMULATOR/blob/main/docs/CONTRIBUTING.md), and copy SPEC.md
   to its `docs/VDP-SPEC.md` in the same sitting.
3. **Change the core.** `core/` stays portable: nothing in it includes a pico-sdk header or touches hardware, so what
   the host tests prove about it holds for the code that ships. Cite the spec by section in comments (`// §8`).
4. **Re-sync the oracle** if a golden or trace moved in the emulator (see
   [Re-syncing the oracle](#re-syncing-the-oracle)).
5. **Run the checks**, on the desktop first and then on the board.

## Re-syncing the oracle

The goldens belong to the emulator. `tests/oracle/` holds a pinned copy, written only by `tools/sync-oracle.mjs`.

1. **Re-capture the golden in AC6502-EMULATOR**, in a commit of its own there, and push it.
2. **Re-sync here** with `node tools/sync-oracle.mjs`. The emulator's `HEAD` must be on its `origin/main`, with a
   clean tree, so the commit the manifest names is exactly what was copied.
3. **Commit the re-sync on its own.**

## Building the firmware

| Preset | Board | Build |
|---|---|---|
| `pico2` | Raspberry Pi Pico 2 | debug: the debug link over USB, statistics, snapshots, injection |
| `pro-debug` | PICO9918 PRO v2.0 | debug |
| `pro-release` | PICO9918 PRO v2.0 | release: no USB, watchdog. This is the build that is published |

```sh
cmake --preset pico2 && cmake --build --preset pico2
node tools/vdpctl.mjs flash                       # picotool load -x -f, then INFO

cmake --preset pro-debug && cmake --build --preset pro-debug
PICOVDP_PRESET=pro-debug node tools/vdpctl.mjs flash
```

The first flash of a board needs it in BOOTSEL (hold BOOT while plugging in USB). After that, a debug build is
reflashed while it runs. `PICOVDP_PRESET` says which build `flash` sends and which ELF a fault record is symbolized
against; it defaults to `pico2`. The Pico 2 drives VGA on GPIO 0–13 with nothing attached; on the PRO the same pins
reach the DAC.

Driving a debug build (all of [DEBUGLINK.md](DEBUGLINK.md) section 8):

```sh
node tools/vdpctl.mjs info                         # build, clock, reset reason, the last fault record
node tools/vdpctl.mjs stats                        # late rows, latency, stage maxima
node tools/vdpctl.mjs inject all                   # every golden checkpoint replayed on the board
node tools/vdpctl.mjs scenes --seconds 10 --stream # the worst-case scenes, snapshots checked
node tools/vdpctl.mjs late                         # a late line on purpose, checked against the host
node tools/vdpctl.mjs fault core1                  # a HardFault; the record, from safe mode
```

`scenes` and `late` need the `host` preset built, for `vdp-scene`.

### The compiler that built the release

The released `picovdp-v1.0.0.uf2` was built with Arm GNU Toolchain 15.3.Rel1 and pico-sdk 2.1.1, the versions tested
in the ACE. Built from the v1.0.0 sources with those versions, it comes out the same, byte for byte, but for the build
date and the build ID. A newer toolchain gives different code: 16.2.Rel1 does. After a change to the code, test a new
build on the card, and name its compiler here when it is released.

To check it, on a Mac with Apple silicon, unpack the toolchain without installing it:

```sh
curl -fLO https://gitlab.arm.com/api/v4/projects/tooling%2Fgnu-toolchains-for-arm/packages/generic/gnu-toolchain/15.3.rel1/arm-gnu-toolchain-15.3.rel1-darwin-arm64-arm-none-eabi.pkg
shasum -a 256 arm-gnu-toolchain-15.3.rel1-darwin-arm64-arm-none-eabi.pkg
# 5fb58dc3bd6684e70a02bd1c654a6b91f044cda241eb3ae663a7b9170491d7b2
pkgutil --expand-full arm-gnu-toolchain-15.3.rel1-darwin-arm64-arm-none-eabi.pkg ~/arm-15.3.rel1
```

Then build the release in a new clone, because a build folder keeps the compiler it was first configured with:

```sh
git clone https://github.com/AC6502/AC6502-PICOVDP.git picovdp-check
cd picovdp-check
git checkout 3ff9e0f && git checkout v1.0.0 -- .
git submodule update --init
git -C external/pico-sdk submodule update --init lib/tinyusb
export PICO_TOOLCHAIN_PATH=~/arm-15.3.rel1/Payload
export SOURCE_DATE_EPOCH=1790208000               # 2026-09-24, the release's build date
cmake --preset pro-release && cmake --build --preset pro-release
shasum -a 256 build/pro-release/firmware/picovdp.uf2
# 0b74cd9875cbffc46de7ec48a9bb6e0d4a76a3e796d2563615e17e6bed94afd5
```

The build stamps two things into the image. The compiler reads the date from `SOURCE_DATE_EPOCH` when it is set. The
build ID is the commit, with `-dirty` added when the files differ from it. v1.0.0 was built just before its own commit
was made, so its ID is `3ff9e0f-dirty`, and the two checkouts above give the same one. Built from the tag itself the
ID is `07c812e`, which is shorter. That moves the data after it, and thousands of bytes differ though the code is the
same.

To show that a change leaves the code alone (a corrected comment, say), commit it, build `pro-release` before and
after it with the same toolchain and the same `SOURCE_DATE_EPOCH`, and compare the two images with `cmp -l`. Only the
build ID's seven characters may differ.

## Files you don't edit by hand

| Files | Made by |
|---|---|
| `tests/oracle/` | `node tools/sync-oracle.mjs`, from AC6502-EMULATOR's goldens and traces |
| `bench/cards/` | `node tools/card.mjs all`, from the emulator's `Video.ts` |
| `fonts/cp437-6x8.bin` | `git -C ../AC6502-BIOS show v1.6:Chars.asm \| node tools/font.mjs extract -` |
| `external/pico-sdk` | the submodule, pinned to 2.1.1 |

## Checks

The card's behavior was written down first, in SPEC.md, and implemented twice: once in AC6502-EMULATOR's `Video.ts`,
in TypeScript, and once here, in C. The C is split in two. `core/` is portable C11 with no hardware in it: it is the
whole card, and it builds and runs on a desktop computer. `firmware/` runs that core on the RP2354A's two processor
cores, with the VGA output and the bus on the chip's programmable I/O. Because the core runs on the desktop, it is
tested there against the emulator directly:

- The emulator's own unit tests run, unchanged, against the C core.
- A fuzzer sends millions of random operations to both and compares every read, every interrupt and every frame.
- Twenty reference pictures (the goldens), captured from real programs running in the emulator (the BIOS, a game and
  the sample cartridges), are redrawn by the core from the same stream of port accesses, and every byte must match.

On the hardware, the same goldens are replayed on the card, first injected over USB and then driven through its bus
pins by an Arduino Nano, while a USB capture card records the VGA output and scores it against the golden. On that
bench, the Nano made 33.6 million reads and writes 2 µs apart, for an hour, under the heaviest drawing load the card
can be given, and none was wrong. What each stage of the project measured, from the first timing test to the run in
the ACE, is in [results/](results/); [phase-14.md](results/phase-14.md) is the run in the ACE.

| Document | What it covers |
|---|---|
| [DESIGN.md](../DESIGN.md) | The rules the project follows, the architecture, the reference tests and the bench |
| [BENCH.md](BENCH.md) | The test bench: the Nano, the capture card and their wiring |
| [TRACE.md](TRACE.md) | The format of the recorded port accesses the goldens are replayed from |
| [DEBUGLINK.md](DEBUGLINK.md) | The debug build's USB link, and `vdpctl`, the tool that drives it |
| [results/](results/) | What each stage of the project measured and checked |

### On the desktop

Run these before sending any change:

```sh
cmake --workflow --preset host        # configure, build, ctest
cmake --workflow --preset host-asan   # the same under ASan and UBSan
```

The `host` preset also builds the Node-API addon, `build/host/host/node/picovdp.node`, against the headers of the
Node on `PATH`. `host-asan` does not build it, because an instrumented addon cannot load into Node. CTest runs the
unit tests and these checks, which can also be run on their own:

```sh
node tools/sync-oracle.mjs --check    # tests/oracle matches its manifest (CTest oracle_pinned)
node tools/check-spec.mjs             # SPEC.md and the emulator's copy are identical (CTest spec_in_step)
node tools/font.mjs --check           # fonts/cp437-6x8.bin is font $00 (CTest font_pinned)
node tools/card.mjs --check           # the cards still replay to their goldens (CTest cards_pinned)
```

`node tools/font.mjs show '$41-$5A'` draws glyphs as 6 × 8 text. With an AC6502-BIOS checkout, the font check also
proves the file still derives from `v1.6:Chars.asm`.

For a change to the core, run it against the emulator too. Build the `host` preset first. Then, in
AC6502-EMULATOR:

```sh
PICOVDP_ADDON=../AC6502-PICOVDP/host/node/Video.cjs npm run test:picovdp
```

That runs the emulator's `Video.test.ts`, unchanged, against the core. In this repository:

```sh
node tools/replay.mjs bios --classes               # a fixture's trace into the core, against tests/oracle (CTest replay_<fixture>)
node tools/replay.mjs --reference                  # every fixture into Video.ts instead: the harness's own check
node tools/fuzz.mjs --scope tiles --ops 10000000   # Video.ts against the core: reads, /INT, status and every frame
node tools/fuzz.mjs --scope frames --ops 8000000   # the same over random layer and sprite scenes, ~27,000 frames
node tools/fuzz.mjs --seed 1 --ops 100000          # the all scope: every read, /INT, and a frame every 5,000 operations
node tools/fuzz.mjs --self --scope tiles           # Video.ts against itself: the harness's own check
```

And with no Node at all, after building the `host` preset (CTest `vdp_replay_<fixture>`, also under `host-asan`):

```sh
build/host/host/replay/vdp-replay --classes tests/oracle/*/*.vdpt.gz
```

With `PICOVDP_SPLIT_CHECK=1` set, the adapter builds every row a second time with the division between the two cores
at another column, and throws if the row or the status differs. Any of the commands above can run that way.

The fuzzer and `replay.mjs --reference` load the emulator's compiled `Video`, so run its `npm run build:cli` first. A
divergence is minimized and written to `build/fuzz/` as an operation list and, when the operations fit a trace, as a
trace.

### With the capture card

With the capture card of [BENCH.md](BENCH.md) attached, the picture is scored too:

```sh
node tools/vdpctl.mjs inject all --capture         # each checkpoint's picture, against its golden
node tools/vdpctl.mjs card dac                     # each channel's sixteen levels, measured
node tools/vdpctl.mjs card palette                 # SPEC §11's 256 entries, to look at
node tools/card.mjs all --png                      # redraw the bench cards from the reference
```

### With the Nano harness

```sh
cd bench/nano && pio run              # pio run -t upload to flash
```

With the Nano wired to the PRO ([BENCH.md](BENCH.md)), and the board on `pro-debug`:

```sh
node tools/vdpctl.mjs bus                          # the wiring check
node tools/vdpctl.mjs conformance --timing all     # all four ports, against Video.ts
node tools/vdpctl.mjs replay all --timing all      # every golden checkpoint through the pins
```

### In an ACE

With the release build on the PRO, the PRO in an ACE, the ACE's serial port connected to the computer and the capture
card attached ([results/phase-14.md](results/phase-14.md)):

```sh
make -C tests/machine                              # the .prg files, into build/machine/
node tools/acectl.mjs info                         # STAT4-STAT6, through BASIC
node tools/acectl.mjs all --version '$10'          # on BIOS 2.0: probe, bus, bios, both cartridges
node tools/acectl.mjs all-1.6 --version '$10'      # on BIOS 1.6: bios, graphics-1, probe, bus
```

`make -C tests/machine` needs cc65, and AC6502-EMULATOR, AC6502-DOCS and AC6502-ASM checked out beside this
repository.

## Conventions

- **The spec has three copies, kept in step.** `SPEC.md` here is canonical. AC6502-EMULATOR's `docs/VDP-SPEC.md` is a
  byte copy, and `docs/SPEC.html` here is its printable rendering. A change to one is a change to all three, made in
  the same sitting. `node tools/check-spec.mjs` fails when the emulator's copy differs or the HTML names another
  draft.
- **The docs are made from the spec.** AC6502-DOCS's pages on the card take their tables and drawings from `SPEC.md`.
  After a change to it, follow *After a change to the video card's specification* in that repository's
  [docs/CONTRIBUTING.md](https://github.com/AC6502/AC6502-DOCS/blob/main/docs/CONTRIBUTING.md#after-a-change-to-the-video-cards-specification).
- **Debug features don't change behavior.** Snapshot, injection and statistics compile out of release builds, and a
  release build must reproduce the debug build's results.
- **Measured beats estimated.** SPEC §18's figures are estimates until something measures them; a measurement goes
  into SPEC.md.
- **pico-sdk stays at 2.1.1**, which is what pico9918's CI builds. [DESIGN.md](../DESIGN.md) section 3 says why.
- US English, and the names: AC6502 (the family), A.C. Wright (the author), A.C. Wright Design (the copyright holder).

## Sending a change

Open a pull request, one change to a pull request. Say what changed and how you checked it, on the desktop and on
which board. An oracle re-sync goes in its own commit.
