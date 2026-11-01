*[Português](Ligacoes)*

# Wiring

HDMI and microSD use the connectors on the board. Only the **PS/2 keyboard**
and the **audio output** need wiring.

> ⚠️ **Check the pin numbers first.** The PS/2 and audio pins (76, 77, 75)
> were chosen as free 3.3 V GPIOs on the side headers but have **not been
> checked on a real board**. Compare them with Sipeed's pinout for your board
> revision. If you use other pins, change them in
> `constraints/tang_nano_20k.cst` and build again.

## Pins used

| Signal | FPGA pin | Where |
|---|---|---|
| 27 MHz clock | 4 | on board |
| Reset button S1 | 88 | on board |
| LEDs 0–5 | 15–20 | on board (see [[Hardware Testing]]) |
| HDMI | 33–40 | on board connector |
| microSD (CLK, CMD, DAT0, DAT3) | 83, 82, 84, 81 | on board slot |
| PS/2 clock | 76 | side header |
| PS/2 data | 77 | side header |
| Audio (PDM) | 75 | side header |

## PS/2 keyboard

Female mini-DIN 6 socket, seen **from the front** (where the plug goes in):

```
      6 [] 5            1  DATA   -> FPGA pin 77
     4      3           3  GND    -> GND
      2    1            4  +5 V   -> 5 V on the header
                        5  CLOCK  -> FPGA pin 76
                        2, 6  not connected
```

**Voltage.** A PS/2 keyboard is a 5 V device and its own pull-up resistors can
put 5 V on the CLOCK and DATA lines. The FPGA pins are 3.3 V. Safe options,
best first:

1. A small **bidirectional level shifter** (the common BSS138 4-channel
   module): HV side to 5 V and the keyboard, LV side to 3.3 V and the FPGA.
2. Power the keyboard from **3.3 V** instead of 5 V. Many keyboards work like
   this; some do not.

The FPGA pins have internal pull-ups enabled, so no extra resistors are
needed on the 3.3 V side.

**USB keyboards:** only those that still speak PS/2 work, through a passive
USB-to-PS/2 adapter (usually older keyboards sold with that adapter in the box).

### Key map

Keys follow the **MSX international layout**: symbols come from the MSX
keycaps, not the PC ones.

| PC key | MSX key |
|---|---|
| Left Alt | GRAPH |
| Right Alt | CODE |
| F1–F5 | F1–F5 |
| F6 | SELECT |
| F7 or End | STOP |
| Page Up | DEAD key |
| Home / Insert / Delete | HOME / INS / DEL |
| Arrows | cursor keys |

## Audio

The sound leaves pin 75 as a 1-bit stream (PDM). An RC low-pass turns it into
audio; a capacitor removes the DC level:

```
pin 75 ──[ 1 kΩ ]──┬──────[ 1 µF ]────► amplifier / line input (tip)
                   │
                 [10 nF]
                   │
GND ───────────────┴─────────────────► amplifier / line input (ground)
```

- 1 kΩ + 10 nF gives a cut-off around 16 kHz.
- Use powered speakers or a line input. **Do not connect headphones directly**.
- The output carries the three PSG channels and the key click.

## microSD

The card goes in the slot on the board. The FPGA only offers a raw SPI port
(I/O ports 40h–41h); there is no disk driver yet, so the card is not usable
from MSX-DOS for now.
