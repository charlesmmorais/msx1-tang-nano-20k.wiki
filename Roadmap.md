*[Português](Roadmap-pt)*

# Roadmap

## Now

1. **Boot C-BIOS on a real board** and fix what shows up
   ([[Hardware Testing]]).
2. Confirm the PS/2 and audio header pins on the board and update the docs.

## Next

3. **Cartridges:** load a ROM (from the microSD card or from flash) into
   slot 1, with the common MegaROM mappers (ASCII 8/16, Konami, Konami SCC).
4. **Disk:** a Nextor driver for the SD SPI port, so MSX-DOS can use the card.
5. **Joystick:** DB9 port on PSG port A/B.
6. **Cassette:** audio input on PSG port A bit 7.

## Later

7. VRAM access-timing limits in the VDP, for software that depends on them.
8. SCC sound, FM (YM2413 / MSX-MUSIC).
9. MSX2 (V9938 VDP, memory mapper, RTC).

## Testing

- More simulation tests: each VDP mode against a reference image, PSG tone
  frequencies, booting C-BIOS until it writes its logo.
- Try the open-source toolchain (Yosys + nextpnr-himbaechel).

Want to help? See
[CONTRIBUTING.md](https://github.com/charlesmmorais/msx1-tang-nano-20k/blob/main/CONTRIBUTING.md)
and run `sh sim/run.sh` before sending changes to the RTL.
