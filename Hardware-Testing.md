*[Português](Teste-na-Placa)*

# Hardware Testing

The design has passed synthesis and simulation but **has not run on a board
yet**. This page is the bring-up checklist. Please report what you see in an
[Issue](https://github.com/charlesmmorais/msx1-tang-nano-20k/issues), even if
everything works.

## Before you start

- [ ] `bios/msx_rom.mem` built from C-BIOS (or an MSX1 ROM) **and the bitstream
      built after that**. A bitstream built without a real ROM boots into
      garbage.
- [ ] PS/2 and audio pins checked against your board (see [[Wiring]]).

## The LEDs

The six LEDs on the board are status lights (lit = condition true):

| LED | Pin | Lit when |
|---|---|---|
| 0 | 15 | CAPS is on (MSX CAPS LED) |
| 1 | 16 | the SD card is selected |
| 2 | 17 | the Z80 is halted (HALT instruction) |
| 3 | 18 | the SDRAM is **not** ready yet |
| 4 | 19 | blinks about every 0.6 s: the 27 MHz clock is running |
| 5 | 20 | the machine is held in reset |

## Step by step

### 1. Load the bitstream

```bash
openFPGALoader -b tangnano20k impl/pnr/msx1_tang20k.fs
```

**Expected:** LED 4 blinks; LEDs 3 and 5 are off; LED 2 is off.

### 2. HDMI

**Expected:** the monitor finds a 720×480 signal. With C-BIOS you see the
C-BIOS logo screen inside a border.

### 3. Keyboard

**Expected:** pressing CAPS LOCK toggles LED 0 (C-BIOS drives the CAPS LED).
Typed keys appear on screen where the BIOS/BASIC accepts input.

### 4. Sound

**Expected:** a short click on each key press. With an MSX BASIC ROM,
`BEEP` or `PLAY "CDEFGAB"` makes tones.

### 5. Reset

Press S1. **Expected:** LED 5 lights while held, the machine restarts.

## Troubleshooting

| What you see | Most likely cause | What to try |
|---|---|---|
| No LED blinks | bitstream not loaded, or the PLL does not lock | load again; check `openFPGALoader` output |
| LED 5 always on | the reset button reads as "pressed": on your board S1 may be low when pressed | in `src/top.v` change `btn_sync <= {btn_sync[1:0], btn_s1}` to use `~btn_s1`, build again |
| LED 3 stays on | SDRAM controller stuck in its start-up sequence | report it in an Issue (include the board revision) |
| "No signal" on the monitor | monitor does not take 480p, cable, or HDMI pins | try another monitor/TV; check the build report pins 33–40 |
| Signal but a solid colour or garbage | ROM missing or wrong | rebuild `bios/msx_rom.mem`, then rebuild the bitstream |
| Picture but LED 2 lights and nothing happens | the CPU executed HALT with interrupts off: usually a bad ROM image | check the ROM files and their order in `make_rom.py` |
| Keyboard does nothing | wrong pins, keyboard needs 5 V, or no PS/2 support | check [[Wiring]], try a level shifter or another keyboard |
| Wrong characters | MSX international layout | expected: symbols follow the MSX keycaps |
| No sound | wrong pin or missing filter | check pin 75 with a scope or an LED; check the RC filter |
| Sound but loud hiss | no low-pass filter | add the 1 kΩ + 10 nF filter from [[Wiring]] |

## What to include in a report

- Board revision and how you loaded the bitstream
- Gowin EDA version and which ROM (C-BIOS version / MSX model)
- The LED states
- A photo of the screen if there is a picture
