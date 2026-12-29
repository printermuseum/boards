# Smoothieboard v1.0

- Author: Mark Cooper and Michael Moon
- Licence: CERN-OHL-1.2 or later
- Source: <https://github.com/Smoothieware/Smoothieboard>
- How: Converted from the Eagle board by Dutchman Electronics 0.6.0. Compare it with the original before you rely on it.

`original/` holds the maker's own files with their names unchanged. `converted/` holds our KiCad version and a drawing of the schematic. `view/` holds a picture and a 3D model.

The maker's file asks for thermal spokes at pads in copper pours. Our KiCad file joins those pads solidly instead, so they need more heat to solder.

## Versions

One board, sold with more or fewer parts. `view/board.glb` holds all of these; `view/board-*.webp` are pictures of each.

- **5XC**: Five drivers, connectors soldered on
- **5X**: Five drivers, no connectors soldered on. The -xM kit had them loose in the box
- **4XC**: Four drivers, connectors soldered on
- **4X**: Four drivers, no connectors soldered on. The -xM kit had them loose in the box
- **3XC**: Three drivers, connectors soldered on
- **3X**: Three drivers, no connectors soldered on. The -xM kit had them loose in the box
- **Bare board**: The unpopulated circuit board
