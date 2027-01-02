# Smoothieboard v1.1

- Author: Smoothie project
- License: CERN OHL 1.2 or later
- Source: [Smoothieware/Smoothieboard](https://github.com/Smoothieware/Smoothieboard/blob/8f87131dce9818a4e395da4c8ebd5a6a4f43c129/smoothieboard-5driver.brd), commit `8f87131dce98`
- How: Converted from the Eagle board by Dutchman Electronics 0.6.1. The schematic was imported by KiCad 11.0.0-rc1, a release candidate, and saved for KiCad 10. Compare it with the original before you rely on it.

`original/` holds the maker's own files with their names unchanged. `converted/` holds our versions; see `converted/notes.md`.

## Versions

One board, sold with more or fewer parts. `view/board.glb` holds all of these; `view/board-*.webp` are pictures of each.

- **5XC**: Five drivers, all MOSFETs, Ethernet, connectors soldered on
- **4XC**: Four drivers, two large and two small MOSFETs, connectors on
- **3XC**: Three drivers, two small MOSFETs, Ethernet chip, no jack
- **0X**: No stepper drivers, no MOSFETs, no connectors soldered
- **5XC custom build**: OEM build: no Ethernet, no third small MOSFET, no D1
- **Bare board**: The unpopulated circuit board
