# How this was converted: Einsy RAMBo

Converted from the Altium board by Dutchman Electronics 0.5.0.

## What is different from the original

- The converted board has 1072 holes; the maker's drill files have 1087.
- 14 pads with no size were left out.
- 1 copper area was left out.
- 6 copper regions or pours were not read, or only their saved copper was kept.
- Thermal relief spokes were not recovered: pads can join copper pours solidly.
- Copper pours can fill differently if you fill them again. Check them if you do.
- Design rules are only partly carried over. Set the maker's rules again before you order boards.
- Solder mask or paste openings of some pads are assumed or missing. Check them before you order boards or a stencil.
- The maker's own file has places where different nets touch or are joined (5 notes). Check them before you make the board.
- Pads or shapes that belonged to no part are in an added stand-in part. It is not a real part.
- Some drawing items on silkscreen, glue or documentation layers were left out.
- Text uses another font, so labels can look a little different.
- The converted board has 1072 holes; the maker's file has 1086.

## Schematic

The schematic was imported by KiCad 11.0.0-rc1, a release candidate, and saved for KiCad 10. Compare it with the original before you rely on it.

`board.circuit.json.gz` is a second format, compressed with gzip. It keeps less than the KiCad file.

The 3D part models the board file points to are not included.

Compare with the maker's files before you order boards from these.
