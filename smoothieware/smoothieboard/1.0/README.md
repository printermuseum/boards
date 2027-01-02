# Smoothieboard v1.0

- Author: Mark Cooper and Michael Moon
- License: CERN-OHL-1.2 or later
- Source: <https://github.com/Smoothieware/Smoothieboard>
- How: Converted from the Eagle board by Dutchman Electronics 0.6.1. Compare it with the original before you rely on it.

`original/` holds the maker's own files with their names unchanged. `converted/` holds our KiCad version and a drawing of the schematic. `view/` holds a picture and a 3D model.

Long or offset pads with a hole, and pads turned at an odd angle, still join copper pours solidly, without thermal spokes, so they need more heat to solder. The maker's file has small areas where copper is not allowed. Our copper covers some of them, so compare those places with the original before you order boards. Some copper areas are fixed shapes in our file, not zones, so KiCad doesn't refill them when you move a track. The 3D model comes from an earlier conversion: some pads and mask openings differ a little from the KiCad file, and it has no thermal spokes.

## Versions

One board, sold with more or fewer parts. `view/board.glb` holds all of these; `view/board-*.webp` are pictures of each.

- **5XC**: Five drivers, connectors soldered on
- **5X**: Five drivers, no connectors soldered on. The -xM kit had them loose in the box
- **4XC**: Four drivers, connectors soldered on
- **4X**: Four drivers, no connectors soldered on. The -xM kit had them loose in the box
- **3XC**: Three drivers, connectors soldered on
- **3X**: Three drivers, no connectors soldered on. The -xM kit had them loose in the box
- **Bare board**: The unpopulated circuit board
