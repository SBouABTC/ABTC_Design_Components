BM Compact - KiCad 10 project library
=====================================

Contents
--------
- BM_Compact.kicad_sym: schematic symbol (34 pins).
- BM_Compact.pretty/BM_Compact_Module.kicad_mod: solder-down footprint.
- BM_Compact.3dshapes/BM_Compact_Module.step: supplied full assembly STEP.
- sym-lib-table and fp-lib-table: project-local library registrations.
- BM_Compact_pinout.csv: source-to-library pin mapping.

Installation
------------
1. Copy all contents of this folder into the root of the KiCad project.
2. If the project already has sym-lib-table or fp-lib-table files, merge the single BM_Compact `(lib ...)` entry instead of overwriting the existing table.
3. Select symbol `BM_Compact:BM_Compact`; its footprint field points to `BM_Compact:BM_Compact_Module`.

Mechanical basis
----------------
- Source PCB outline: 19.50 mm x 35.50 mm, thickness 1.00 mm.
- Two rows of 17 castellated contacts, 1.20 mm pitch.
- Footprint origin: center of the module outline.
- Motherboard land size: 1.80 mm x 0.90 mm. This gives 0.90 mm under the module and 0.90 mm exposed outside the castellated edge.
- The module contains two RF antennas at the top edge: ANT121 (Johanson 2450AT18A0100001E) at the top-left and E231 (Ignion NN02-201 ONE mXTEND) at the top-right.
- ANT121 rule area: 6.50 mm x 6.50 mm, X=-9.75..-3.25 mm and Y=-17.75..-11.25 mm relative to the footprint origin. This follows the Johanson reference ground-clearance dimensions.
- E231 rule area: 15.00 mm x 5.00 mm measured from the top-right module corner, X=-5.25..9.75 mm and Y=-17.75..-12.75 mm. This follows the Ignion Wi-Fi 6E reference clearance-area dimensions and covers the complete 7 mm x 3 mm antenna body on the source PCB.
- The two rule areas overlap intentionally. Their union keeps the full top 5.00 mm strip of the 19.50 mm-wide module free of carrier-PCB copper; the ANT121 area extends a further 1.50 mm downward at the left corner.
- Both are named KiCad rule areas applied to `*.Cu`. Tracks, vias, pads, copper pours and other footprints are forbidden. Their boundaries and names are also drawn on Cmts.User.
- The F.Fab layer shows the actual positions and body outlines of ANT121 and E231 extracted from BlueModule_Compact(1).kicad_pcb.
- For best radiation performance, place the module top edge at or beyond an edge of the carrier PCB and keep metallic objects, shields, batteries and enclosures away from both antenna regions. A carrier PCB continuing beyond the antenna edge can still detune the antennas even when its copper layers are cleared.

RF reference documents
----------------------
- Johanson 2450AT18A0100001E datasheet, Rev 4.0: https://www.johansontechnology.com/docs/3827/Antenna-2450AT18A0100001E-Rev4.0.pdf
- Ignion ONE mXTEND NN02-201 user manual, December 2025: https://ignion.io/files/UM_NN02-201.pdf

Pin numbering
-------------
- Pins 1..17: left edge, top to bottom.
- Pins 18..34: right edge, bottom to top.
This creates continuous perimeter numbering and maps J311-1..17 to pins 1..17 and J312-1..17 to pins 18..34.

3D alignment
------------
The supplied STEP was exported with the original PCB absolute coordinates. The footprint applies an offset of X=-140.25 mm, Y=-132.25 mm, Z=0 to place the module outline center at the footprint origin. Verify the 3D view once in the destination project, especially if the STEP is later regenerated with a different auxiliary origin.
