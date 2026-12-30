# How this was converted: Printrboard F6

Converted from the Eagle board by Dutchman Electronics 0.6.1.

## What is different from the original

- Long or offset pads with a hole, and pads turned at an odd angle, still join copper pours solidly, without thermal spokes, so they need more heat to solder.
- Some copper areas are fixed shapes in our file, not zones, so KiCad doesn't refill them when you move a track.
- Design rules are only partly carried over. Set the maker's rules again before you order boards.
- 320 keep-out drawings were left out, so keep-out areas are not checked.
- Solder mask or paste openings of some pads are assumed or missing. Check them before you order boards or a stencil.
- Some milled slots or drill lines were not read. Compare holes and cut-outs with the original.
- Some drawing items on silkscreen, glue or documentation layers were left out.
- Text uses another font, so labels can look a little different.
- The converted board has 424 holes; the maker's file has 426.

## Schematic

The schematic was imported by KiCad 11.0.0-rc1, a release candidate, and saved for KiCad 10. Compare it with the original before you rely on it.

`board.circuit.json.gz` is a second format, compressed with gzip. It keeps less than the KiCad file.

Compare with the maker's files before you order boards from these.
