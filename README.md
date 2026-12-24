# KiCad PCB Designs

## `rf_transmitter` — ADL5610 4-Layer 50 Ω CPWG RF Gain Block

A compact, 50 Ω impedance-matched 4-layer RF amplifier PCB built around the **ADL5610** gain block (`U1`), featuring edge-mount SMA connectors, an integrated bias tee, and a lumped-element output matching/filter network.

### Circuit Architecture
- **Active Stage (`U1`)**: `ADL5610` (`SOT-89-3_Handsoldering`), powered by `+5V` via a 2-pin 2.54 mm header (`J3`).
- **RF Input**: Edge-mount SMA (`J1`) → `C1` (`10 pF`, 0402 DC block) → `U1` RFIN.
- **Bias Tee & Decoupling**: `+5V` → `C6` (`1.0 µF`, 0603) + `C5` (`100 pF`, 0402) + `C3` (`10 pF`, 0402) → `L2` (`18 nH`, 0603 RF choke).
- **Output Matching / Filter**: `C2` (`1.2 pF` shunt) → `L1` (`1.8 nH` series) → `C4` (`10 pF` series DC block) → `C7` (`1.0 pF` shunt) → `L3` (`2.7 nH` series) → `C8` (`1.0 pF` shunt) → Edge-mount SMA (`J2`).

### PCB & Stackup Specifications
- **Board Dimensions**: `34.15 mm × 18.15 mm` (**619.82 mm²**), `1.56 mm` nominal thickness
- **Layer Stackup (4-Layer FR4, $\varepsilon_r = 4.5$, $\tan\delta = 0.02$)**:
  - `F.Cu` (`0.035 mm`): 50 Ω CPWG RF signal routing, `+5V` power, and solid `GND` pour
  - Prepreg (`0.20 mm`)
  - `In1.Cu` (`0.035 mm`): Solid `GND` reference plane
  - Core (`1.00 mm`)
  - `In2.Cu` (`0.035 mm`): Solid `GND` plane (stackup symmetry & shielding)
  - Prepreg (`0.20 mm`)
  - `B.Cu` (`0.035 mm`): Solid `GND` plane
- **Controlled Impedance**: `0.340 mm` trace width with `0.200 mm` coplanar gap (`~50 Ω` CPWG over `0.20 mm` prepreg).
- **Power & Thermal**: `0.800 mm` `+5V` trace, solid `F.Cu` ground connections on RF shunt components, 3×3 thermal/ground via array under `U1` (`61` total `GND` vias), and coplanar RF fence stitching vias.
- **Verification (KiCad 10.0.9)**: `0` ERC violations, `0` PCB DRC violations, `0` unconnected items.

### Repository Structure
```text
.
└── rf_transmitter/
    ├── rf_transmitter.kicad_sch        # KiCad schematic
    ├── rf_transmitter.kicad_pcb        # 4-layer PCB layout
    ├── rf_transmitter.kicad_pro        # KiCad project settings
    ├── rf_transmitter-*.gbr / .gbrjob  # Root Gerber files
    ├── output/                         # Schematic & PCB PDFs, PTH/NPTH drill files
    └── fab/
        ├── rf_transmitter-generic-manufacturing/      # Protel Gerbers, drills, BOM, POS
        └── rf_transmitter-generic-manufacturing.zip   # Ready-to-fab manufacturing archive
```
