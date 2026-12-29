# Smoothieboard without drivers

- Author: Logxen (commit author)
- Licence: CERN-OHL-1.2 or later
- Source: <https://github.com/Smoothieware/Smoothieboard/tree/52bfe6d>
- How: Converted from the Eagle board by Dutchman Electronics 0.6.0. Compare it with the original before you rely on it.

`original/` holds the maker's own files with their names unchanged. `converted/` holds our KiCad version and a drawing of the schematic. `view/` holds a picture and a 3D model.

The maker's file asks for thermal spokes at pads in copper pours. Our KiCad file joins those pads solidly instead, so they need more heat to solder.
