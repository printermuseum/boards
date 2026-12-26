# GLCD to Azteeg X5 Mini adapter (GLCD2X5 V1.0)

- Author: Kevin Warner (MIY Olympia), for UltiBots
- Licence: CERN-OHL-1.2 or later
- Source: <https://github.com/Verohomie/GLCD2X5>
- How: rebuilt as a KiCad board from the DesignSpark PCB file by a script made for this one file. The outline, pads, vias, tracks and silkscreen places come from that file. Compare it with the original before you rely on it.

What differs from the original:

- The copper pour is not in the KiCad board.
- The net names are ours.
- The silkscreen uses the KiCad font.
- The schematic is not converted.
- The 3D model shows box headers on top and sockets underneath. The sockets are our reading of how the board plugs onto the two pin headers of the Azteeg X5 Mini.

`original/` holds the maker's own files with their names unchanged. `converted/` holds our KiCad version. `view/` holds a picture and a 3D model.
