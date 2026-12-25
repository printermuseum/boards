# How this was converted: F6 1.4

Rebuilt from the Gerber and drill files by Dutchman Electronics 0.5.0.

## What is different from the original

- Gerber files hold no parts and no net list as a CAD file does: the parts in this board file are made from the pads, so do not rely on part names or nets.
- Pads or shapes that belonged to no part are in an added stand-in part. It is not a real part.
- Some pads have no pad number.
- Some milled slots or drill lines were not read. Compare holes and cut-outs with the original.
- The source has no board outline that could be read.

## Schematic

The schematic pages are pictures made from the maker's PDF.

`board.circuit.json.gz` is a second format, compressed with gzip. It keeps less than the KiCad file.

Compare with the maker's files before you order boards from these.
