# How this was converted: Cohesion3D Mini 2.3

Converted from the Eagle board by Dutchman Electronics 0.6.1.

## What is different from the original

- The maker's file has small areas where copper is not allowed. Our copper covers some of them, so compare those places with the original before you order boards.
- The boards were made with a blue solder mask and gold-plated pads (ENIG). We set both in the KiCad file.
- The colours and connector shapes of the 3D model follow photos of the real board.
- The designer's printed text is on Eagle layer 156, CUSTOMSILK. We put it on the top silkscreen.
- Copper pours can fill differently if you fill them again. Check them if you do.
- Design rules are only partly carried over. Set the maker's rules again before you order boards.
- 311 keep-out drawings were left out, so keep-out areas are not checked.
- Solder mask or paste openings of some pads are assumed. Check them before you order boards or a stencil.
- KiCad's rule check reports nets that touch. These are the solder jumpers the designer closed on purpose.
- Some drawing items on silkscreen, glue or documentation layers were left out.
- Text uses another font, so labels can look a little different.

## Schematic

The schematic was imported by KiCad 11.0.0-rc1, a release candidate, and saved for KiCad 10. All 139 connections between parts on the board are the same in it. KiCad writes a 0 after the names of the end stop connectors, for example XMN0 for XMN.

`board.circuit.json.gz` is a second format, compressed with gzip. It keeps less than the KiCad file.

Compare with the maker's files before you order boards from these.
