# How this was converted: Archimajor

> **Do not order boards from this version: on inner copper layer 3 the conversion added 1,026 rings around pads and vias that the maker's own manufacturing files do not have. At 139 places they meet the copper plane, which would short them. A corrected conversion is being prepared.**

Converted from the Altium board by Dutchman Electronics 0.6.2.

## What is different from the original

- 2 copper areas were left out.
- 8 copper regions or pours were not read, or only their saved copper was kept.
- Thermal relief spokes were not recovered: pads can join copper pours solidly.
- Copper pours can fill differently if you fill them again. Check them if you do.
- Design rules are only partly carried over. Set the maker's rules again before you order boards.
- Solder mask or paste openings of some pads are assumed or missing. Check them before you order boards or a stencil.
- Some pieces of copper connect to nothing, as in the saved file.
- Some drawing items on silkscreen, glue or documentation layers were left out.
- Text uses another font, so labels can look a little different.

## Schematic

The schematic was imported by KiCad 11.0.0-rc1, a release candidate, and saved for KiCad 10. Compare it with the original before you rely on it.

`board.circuit.json.gz` is a second format, compressed with gzip. It keeps less than the KiCad file.

The 3D part models the board file points to are not included.

Compare with the maker's files before you order boards from these.
