*[Português](Primeiros-Passos)*

# Getting Started

From a fresh clone to an MSX on your screen. Each step links to a page with
more detail.

## What you need

- Sipeed **Tang Nano 20K** and a USB-C cable
- An HDMI monitor or TV that accepts **720×480p** (most do)
- A **PS/2 keyboard** (or a USB keyboard that supports PS/2 through a passive adapter)
- A few wires, two resistors and capacitors for audio — see [[Wiring]]
- **Gowin EDA** (free Education edition is enough) — or only the bitstream if someone built it for you
- **Python 3**, to build the ROM image
- **openFPGALoader** or the Gowin Programmer, to load the bitstream

## 1. Get the code

```bash
git clone https://github.com/charlesmmorais/msx1-tang-nano-20k
cd msx1-tang-nano-20k
```

## 2. Make the ROM image

The ROM is not in the repository. Download [C-BIOS](https://cbios.sourceforge.net/)
(free, open source MSX BIOS) and use its MSX1 files:

```bash
python3 tools/make_rom.py cbios_main_msx1.rom cbios_logo_msx1.rom
```

If you own an original MSX1 system ROM (32 KB, BIOS + BASIC):

```bash
python3 tools/make_rom.py msx1.rom
```

This writes `bios/msx_rom.mem`. The ROM is built **into** the bitstream, so
every time you change it you must build again.

## 3. Build the bitstream

```bash
gw_sh scripts/build.tcl
```

or open `msx1_tang20k.gprj` in the Gowin IDE. Details: [[Building]].

## 4. Wire the keyboard and audio

The HDMI and the microSD slot are on the board. The PS/2 keyboard and the
audio output need a few wires on the side headers: see [[Wiring]].

## 5. Load it

```bash
openFPGALoader -b tangnano20k impl/pnr/msx1_tang20k.fs
```

This loads it into the FPGA until power is removed. Add `-f` to write it to
flash so it starts at every power-up.

## 6. Check it works

Follow the checklist in [[Hardware Testing]]: LEDs first, then HDMI, keyboard
and sound.

> The design passes synthesis and a full-system simulation, but it has **not
> been tested on a board yet**. If something does not work, the
> [[Hardware Testing]] page lists what to look at, and an Issue with your
> findings helps everyone.
