# BlueModule Ultra-Compact — KiCad 10 library

Generated from `BlueModule_Ultra-Compact.kicad_pcb` revision C.

## Contents

- `BlueModule_UltraCompact.kicad_sym`: schematic symbol with 38 uniquely numbered pins.
- `BlueModule_UltraCompact.pretty/BM_UltraCompact_38Pad.kicad_mod`: solder-down carrier-board footprint.
- `BM_UltraCompact_pin_map.csv`: correspondence with the three edge connectors in the source PCB.

## Geometry

- Module outline: **13.00 × 24.00 mm**.
- Contact pitch: **1.20 mm**.
- 14 contacts on the left edge, 10 on the bottom edge and 14 on the right edge.
- Footprint origin: module geometric centre.
- Default orientation: antenna at the top (`Y < 0`).
- Carrier pads: **0.90 × 2.00 mm**. They overlap the module by 0.80 mm and project 1.20 mm beyond its edge for a visible solder fillet.
- Paste reduction: 0.05 mm per side.
- An all-copper keepout is included below the upper 6.20 mm antenna region.

## Pin numbering

Numbering follows the physical perimeter:

1. Pins 1–14: down the left edge, from top to bottom (`J151` pins 1–14).
2. Pins 15–24: across the bottom edge, from left to right (`J153` pins 10–1).
3. Pins 25–38: up the right edge, from bottom to top (`J152` pins 1–14).

This converts the duplicate 1–14 / 1–10 / 1–14 connector numbering into one unambiguous component numbering scheme.

## Install in a project

1. Copy this folder into the KiCad project directory.
2. In **Preferences → Manage Symbol Libraries**, add `${KIPRJMOD}/BM_UltraCompact_KiCad10/BlueModule_UltraCompact.kicad_sym` with nickname `BlueModule_UltraCompact`.
3. In **Preferences → Manage Footprint Libraries**, add `${KIPRJMOD}/BM_UltraCompact_KiCad10/BlueModule_UltraCompact.pretty` with the same nickname.
4. Place symbol `BM_UltraCompact`; its footprint field is already set to `BlueModule_UltraCompact:BM_UltraCompact_38Pad`.

## Engineering note

The contact centres and signal mapping are extracted directly from the source PCB. The 2.00 mm carrier-pad length and the conservative antenna keepout are land-pattern decisions for solderability/RF robustness; verify them on the first assembly panel and adjust paste/fillet length to the chosen process.
