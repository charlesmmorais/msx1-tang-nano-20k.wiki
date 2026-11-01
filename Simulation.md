*[Português](Simulacao)*

# Simulation

The whole machine can be simulated with [Icarus Verilog](https://steveicarus.github.io/iverilog/):
CPU, ROM, SDRAM controller (with a model of the SDRAM), VDP, PSG, PPI and the
PS/2 keyboard. The same test runs in GitHub Actions on every push and pull
request.

## Running it

Install Icarus Verilog (Linux: `apt install iverilog`; Windows:
`winget install Icarus.Verilog`) and Python 3, then from the repository root:

```bash
sh sim/run.sh
```

It takes about a minute and simulates ~34 ms of machine time. A good run ends with:

```
ok  : check 0 = 55
...
ok  : interrupt, VDP status = 80
info: 12 RAM accesses, 0 extra wait states (after SDRAM init)
PASS - frame written to sim/frame.ppm
```

## What it checks

`sim/make_test_rom.py` writes a small hand-assembled Z80 program
(`sim/test_rom.mem`) that reports results by writing to I/O ports the
testbench watches:

| Check | Exercises |
|---|---|
| 55, AA | writes and reads in RAM (SDRAM, slot 3) |
| 77 | CALL/RET with the stack in RAM |
| 3C, C3 | VRAM write, read-address setup, read-ahead buffer |
| B8 | PSG register write and read back |
| FE | PS/2 frame → key map → PPI port B (SPACE held) |
| F0 | PPI port A (slot register) read back |
| interrupt | VDP frame interrupt, IM 1, status flag |
| collision | two overlapping sprites set the collision flag |

It also builds a Graphics I screen (checkerboard tiles, a row of boxes, two
overlapping sprites) and saves one HDMI frame to `sim/frame.ppm`. Open it with
any image viewer that reads PPM (GIMP, IrfanView), or convert it:

```bash
python3 -c "from PIL import Image; Image.open('sim/frame.ppm').save('frame.png')"
```

## Files

| File | Purpose |
|---|---|
| `sim/tb_top.v` | testbench: clock, PS/2 stimulus, checks, frame dump |
| `sim/sdram_model.v` | small SDR SDRAM model (CAS 2, flags illegal commands) |
| `sim/gowin_stubs.v` | stand-ins for rPLL, CLKDIV, OSER10, ELVDS_OBUF |
| `sim/make_test_rom.py` | builds the test program |
| `sim/run.sh` | compiles and runs everything |

## Adding a test

1. Add instructions to `sim/make_test_rom.py`; report a value with
   `OUT (10h),A`.
2. Add the expected value to `expect[]` in `sim/tb_top.v` and update the
   count checked at the end.
3. Run `sh sim/run.sh`.

Ideas: each VDP mode compared against a reference image, PSG tone frequency,
booting C-BIOS until it writes its logo to VRAM.
