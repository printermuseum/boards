# How this was converted: RAMBo 1.3 1.3L

Converted from the Eagle board by Dutchman Electronics 0.6.0.

## What is different from the original

- 81 cut-outs in copper pours were left out: a pour may cover an area that should stay free.
- The maker's file asks for thermal spokes at pads in copper pours. Our KiCad file joins those pads solidly instead, so they need more heat to solder.
- Copper pours can fill differently if you fill them again. Check them if you do.
- Design rules are only partly carried over. Set the maker's rules again before you order boards.
- 552 keep-out drawings were left out, so keep-out areas are not checked.
- Solder mask openings are about 0.1 mm smaller on each side than in the maker's Gerber files.
- Solder mask or paste openings of some pads are assumed or missing. Check them before you order boards or a stencil.
- The maker's own file has places where different nets touch or are joined (1 note). Check them before you make the board.
- Some pads have no pad number.
- Some drawing items on silkscreen, glue or documentation layers were left out.
- Text uses another font, so labels can look a little different.

## Schematic

The schematic was imported by KiCad 11.0.0-rc1, a release candidate, and saved for KiCad 10. Compare it with the original before you rely on it.

`board.circuit.json.gz` is a second format, compressed with gzip. It keeps less than the KiCad file.

Compare with the maker's files before you order boards from these.
