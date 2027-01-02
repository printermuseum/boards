# Smoothieboard without drivers

- Author: Logxen (commit author)
- License: CERN-OHL-1.2 or later
- Source: <https://github.com/Smoothieware/Smoothieboard/tree/52bfe6d>
- How: Converted from the Eagle board by Dutchman Electronics 0.6.2. Compare it with the original before you rely on it.

`original/` holds the maker's own files with their names unchanged. `converted/` holds our KiCad version and a drawing of the schematic. `view/` holds a picture and a 3D model.

Pads turned at an odd angle still join copper pours solidly, without thermal spokes, so they need more heat to solder. Some copper areas are fixed shapes in our file, not zones, so KiCad doesn't refill them when you move a track.
