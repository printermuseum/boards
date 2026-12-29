# How this was converted: ARMadaptor

Converted from the Eagle board by Dutchman Electronics 0.6.0.

## What is different from the original

- The maker's file asks for thermal spokes at pads in copper pours. Our KiCad file joins those pads solidly instead, so they need more heat to solder.
- Design rules are only partly carried over. Set the maker's rules again before you order boards.
- Solder mask or paste openings of some pads are assumed or missing. Check them before you order boards or a stencil.
- The source has no board outline that could be read.
- Text uses another font, so labels can look a little different.

## Schematic

The schematic was imported by KiCad 11.0.0-rc1, a release candidate, and saved for KiCad 10. Compare it with the original before you rely on it.

`board.circuit.json.gz` is a second format, compressed with gzip. It keeps less than the KiCad file.

Compare with the maker's files before you order boards from these.
