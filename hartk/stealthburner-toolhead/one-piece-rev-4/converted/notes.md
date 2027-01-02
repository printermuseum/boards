# How this was converted: Stealthburner Toolhead Board one piece, rev 4

Rebuilt from the Gerber and drill files by Dutchman Electronics 0.6.2.

## What is different from the original

- The board outline was read from the maker's keep-out layer file (.gko). Compare it with the original.
- Gerber files hold no parts and no net list as a CAD file does: the parts in this board file are made from the pads, so do not rely on part names or nets.
- Pads or shapes that belonged to no part are in an added stand-in part. It is not a real part.
- Some pads have no pad number.
- Some Gerber shapes were not closed and were closed with a straight line.

## Schematic

The schematic pages are pictures made from the maker's PDF.

`board.circuit.json.gz` is a second format, compressed with gzip. It keeps less than the KiCad file.

Compare with the maker's files before you order boards from these.
