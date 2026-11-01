*[Português](Arquitetura)*

# Architecture

```
            ┌──────────────────────────── 27 MHz system clock ───────────────────────────┐
 PS/2 ─► ps2_decoder ─► msx_keymap ─► PPI port B      PPI port A ─► slot_ctrl
                                         │                              │
                                   ┌─────┴──────┐   memory    ┌─────────┴─────────┐
                                   │  Z80 tv80  │◄───────────►│ ROM 48 KB (BSRAM) │ slot 0
                                   │ 3.58 MHz   │             │ RAM 64 KB (SDRAM) │ slot 3
                                   └─────┬──────┘             └───────────────────┘
                                         │ I/O
          ┌──────────────┬───────────────┼───────────────┬──────────────┐
       VDP 98h-99h    PSG A0h-A2h     PPI A8h-ABh     SD 40h-41h
     TMS9918A          AY-3-8910        i8255          SPI port
   16 KB VRAM            │                                 │
       │              PDM DAC ─► pin 75               microSD slot
   TMDS + OSER10 ─► HDMI
```

## Clocks

```
27 MHz crystal ─► rPLL ─► 135 MHz ─────────────► OSER10 serializers (HDMI)
                            └─► CLKDIV /5 ─► 27 MHz  pixel clock = system clock
```

- **One clock domain.** Everything runs at 27 MHz; there are no clock-domain
  crossings.
- **CPU clock enable** from a phase accumulator: on average exactly
  27 MHz × 3579545 / 27000000 = 3.579545 MHz (pulses every 7 or 8 clocks).
- **PSG** gets every second CPU pulse: 1.789773 MHz.
- The 27 MHz comes from `CLKDIV` instead of the crystal so it is
  phase-aligned with the 135 MHz clock, which `OSER10` requires.

## CPU

`src/cpu/tv80/` is the [tv80](https://github.com/hutch31/tv80) core
(Verilog port of T80, MIT license), unmodified. `src/cpu/tv80_msx.v` is
`tv80s` with the clock enable exposed. As on a real MSX, every M1 (opcode
fetch) cycle gets one wait state.

## Memory and slots

PPI port A (I/O A8h) chooses the primary slot of each 16 KB page.

| Page | Slot 0 | Slot 1 | Slot 2 | Slot 3 |
|---|---|---|---|---|
| 0000–3FFF | ROM | – | – | RAM |
| 4000–7FFF | ROM | – | – | RAM |
| 8000–BFFF | ROM | – | – | RAM |
| C000–FFFF | – | – | – | RAM |

### SDRAM controller

The GW2AR-18C has a 64 Mbit SDRAM (2M × 32) inside the package, reached
through fixed port names (`O_sdram_*`, `IO_sdram_dq`).
`src/memory/sdram_ctrl.v`:

- maps the MSX byte address to row = A15–A10, column = A9–A2, byte lane = A1–A0, bank 0;
- does one ACTIVATE + READ/WRITE with auto-precharge per access, CAS latency 2;
- drives the SDRAM clock with the inverted system clock (commands are sampled
  half a cycle after they are sent; read data is taken 3 clocks after READ);
- refreshes every 384 clocks (14.2 µs);
- holds the CPU with WAIT until the access is done. In simulation this never
  costs a wait state after the 0.3 ms power-up.

## VDP (TMS9918A)

- 16 KB VRAM in dual-port BSRAM: **port A** for the CPU, **port B** for the
  renderer.
- **Line renderer:** each TMS line is drawn into a line buffer (2 × 256 ×
  4-bit colour index) during the two HDMI lines before it is shown: 32 tiles
  (40 in text mode) with name, pattern and colour fetches, then the sprites.
  Worst case about 750 of the 1,716 clocks available.
- **Sprites:** scans the attribute table in priority order; up to 4 per line,
  sets the 5th-sprite flag and number, sets the collision flag when two sprite
  pixels meet, colour 0 is transparent but still collides.
- **Output:** 720×480p (858 × 525 total, 27 MHz). The 256×192 picture is
  doubled to 512×384 at offset (104, 48); the rest shows the backdrop colour (R7).
- **Frame interrupt** at the end of the last TMS line.

## PSG (AY-3-8910)

Tones at ce/(16·TP), noise from a 17-bit LFSR at ce/(16·NP), 16-step envelope
at ce/(256·EP) with all shapes, logarithmic volume table. Port A (R14) is an
input (returns FFh: no joysticks), port B (R15) an output.

## PPI (i8255)

Port A: slots. Port B: keyboard columns of the row in port C bits 0–3.
Port C bit 6 drives the CAPS LED (LED 0), bit 7 the key click.

## Keyboard

`ps2_decoder.v` syncs and filters the PS/2 lines, checks start, parity and
stop bits, folds the E0/F0 prefixes into flags and drops a frame that stalls
for more than ~1 ms. `msx_keymap.v` turns make/break codes into the 9 × 8 MSX
matrix (international layout).

## I/O summary

| Port | R/W | Function |
|---|---|---|
| 40h | W / R | SD: send byte / last byte received |
| 41h | W / R | SD: bit 0 select card, bit 1 fast clock / status |
| 98h | R/W | VDP VRAM data |
| 99h | R/W | VDP status / control |
| A0h | W | PSG register address |
| A1h | W | PSG register write |
| A2h | R | PSG register read |
| A8h–ABh | R/W | PPI ports A, B, C, control |
