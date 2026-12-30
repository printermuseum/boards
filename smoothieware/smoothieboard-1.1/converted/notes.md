# How this was converted: Smoothieboard v1.1

Converted from the Eagle board by Dutchman Electronics 0.6.1.

## What is different from the original

- Long or offset pads with a hole, and pads turned at an odd angle, still join copper pours solidly, without thermal spokes, so they need more heat to solder.
- The maker's file has small areas where copper is not allowed. Our copper covers some of them, so compare those places with the original before you order boards.
- Copper pours can fill differently if you fill them again. Check them if you do.
- Some copper areas are fixed shapes in our file, not zones, so KiCad doesn't refill them when you move a track.
- The 3D model comes from an earlier conversion: some pads and mask openings differ a little from the KiCad file, and it has no thermal spokes.
- Design rules are only partly carried over. Set the maker's rules again before you order boards.
- 732 keep-out drawings were left out, so keep-out areas are not checked.
- Solder mask or paste openings of some pads are assumed or missing. Check them before you order boards or a stencil.
- The maker's own file has places where different nets touch or are joined (10 notes). Check them before you make the board.
- Pads or shapes that belonged to no part are in an added stand-in part. It is not a real part.
- Some pads have no pad number.
- Some drawing items on silkscreen, glue or documentation layers were left out.
- Text uses another font, so labels can look a little different.

## Schematic

The schematic was imported by KiCad 11.0.0-rc1, a release candidate, and saved for KiCad 10. Compare it with the original before you rely on it.

`board.circuit.json.gz` is a second format, compressed with gzip. It keeps less than the KiCad file.

Compare with the maker's files before you order boards from these.
