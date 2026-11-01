*[Português](Compilacao)*

# Building

You need `bios/msx_rom.mem` first ([[Getting Started]], step 2). The ROM is
stored inside the bitstream, so build again whenever you change it.

## Command line (recommended)

With Gowin EDA installed, from the repository root:

```bash
gw_sh scripts/build.tcl
```

On Windows the tool is in `C:\Gowin\<version>\IDE\bin\gw_sh.exe`. A full
build takes one to two minutes. The result:

| File | What it is |
|---|---|
| `impl/pnr/msx1_tang20k.fs` | bitstream to load into the board |
| `impl/pnr/msx1_tang20k.rpt.txt` | resource usage |
| `impl/pnr/msx1_tang20k_tr_content.html` | timing report (look at *Max Frequency Summary*) |

## Gowin IDE

1. Open `msx1_tang20k.gprj`.
2. *Project → Configuration → Dual-Purpose Pin*: tick **MSPI, SSPI, READY and
   DONE** as regular I/O (the build script does this for you).
3. Run *Synthesize*, then *Place & Route*.

## What a good build looks like

| Item | Expected |
|---|---|
| Logic | about 5,200 LUT/ALU (26%) |
| BSRAM | 33 of 46 |
| Timing | Fmax around 54 MHz for the 27 MHz clock, no negative slack |

These warnings are normal and can be ignored:

- `Generic routing resource will be used to clock signal 'sys_clk_d'`
- `'pll/div5/CLKOUT.default_gen_clk' was determined to be a clock but was not created`
- `Expression size 32 truncated to fit in target size ...`

## Common errors

| Message | Cause | Fix |
|---|---|---|
| `$readmemh` cannot open `bios/msx_rom.mem` | ROM image missing | run `tools/make_rom.py` |
| `Not support ... DPB WRITE_MODE ...` | an edited RAM description uses read-before-write | keep the "normal" write style used in `tms9918a.v` |
| a pin is "already used" or an I/O bank voltage conflict | `.cst` changed | use LVCMOS33 for every user pin |

## Loading the bitstream

```bash
openFPGALoader -b tangnano20k impl/pnr/msx1_tang20k.fs      # until power off
openFPGALoader -b tangnano20k -f impl/pnr/msx1_tang20k.fs   # into flash
```

The Gowin Programmer also works: device GW2AR-18C, operation *SRAM Program*
(until power off) or one of the flash modes (permanent).

## Open-source toolchain

Yosys + nextpnr-himbaechel (Apicula) support the GW2A family, but this design
has **not been tried** with them (embedded SDRAM, OSER10 and ELVDS_OBUF are
the parts most likely to need work). Reports are welcome.
