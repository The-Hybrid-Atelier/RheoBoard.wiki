## v2 components

Key parts for one RheoBoard v2 are listed below. For the full component references, open the [main schematic](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/RheoBoard_PCB/RheoBoard_v2/Altium/MAIN.SchDoc) and [power schematic](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/RheoBoard_PCB/RheoBoard_v2/Altium/POWER.SchDoc) in the [Altium project](PCB-Design#v2-files-and-libraries).

| Component | Qty | Part | v2 reference |
| --- | ---: | --- | --- |
| Air pumps | 2 | ZR370-02PM, 4.5 V | `PUMP_1`, `PUMP_2` |
| External valves | 2 | FA0520E, 6 V | Connect to J8 and J9 |
| Valve connectors | 2 | B2B-XH-A, 2-pin JST XH | J8, J9 |
| Pressure sensor | 1 | MPRLS0025PA00001A | S1 |
| PWM controller | 1 | PCA9685PW,118 | U1 |
| Pump and valve regulators | 2 | TPS563203DRLR | U2 (4.5 V), U3 (6 V) |
| 3.3 V regulator | 1 | TPS56339DDCT | U4 |
| Pushbuttons | 4 | B3F-1020 | SW1–SW4 |

For the earlier KiCad board, see the [v1.05 assembly package](#v105-assembly-package). For the DIY or portable build, see [Parts to buy](Parts-to-buy) or [Portable parts to buy](Portable-parts-to-buy).

## v1.05 assembly package

Use the [JLCPCB order folder](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/RheoBoard_PCB/RheoBoard_v1.05/Manufacturing/JLCPCB) and its ordering guide. Upload these three matching files together:

| Item | File | Use |
|---|---|---|
| Fabrication ZIP | [RheoBoard_v1.05_fabrication.zip](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/RheoBoard_PCB/RheoBoard_v1.05/Manufacturing/JLCPCB/RheoBoard_v1.05_fabrication.zip) | PCB fabrication upload |
| Assembly BOM | [BOM_RheoBoard_v1.05_no_pumps.csv](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/RheoBoard_PCB/RheoBoard_v1.05/Manufacturing/JLCPCB/BOM_RheoBoard_v1.05_no_pumps.csv) | 142 component positions; pumps excluded |
| Placement file (CPL) | [CPL_RheoBoard_v1.05_no_pumps.csv](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/RheoBoard_PCB/RheoBoard_v1.05/Manufacturing/JLCPCB/CPL_RheoBoard_v1.05_no_pumps.csv) | Matching positions and rotations for those 142 parts |

The assembly BOM includes **142 positions per board**: 137 surface-mount parts and five through-hole connectors (`J2`, `J3`, `J19`, `U9`, `U10`). It contains 51 BOM groups and 46 distinct LCSC part codes. `U9` and `U10` are the valve connectors, not the external valves.

For five assembled boards, set **both PCB quantity and assembly quantity to 5**, and choose **Standard PCBA, Top Side**, as specified in the order folder's guide.

The two pumps (`U8`, `U11`) are excluded from the assembly package. Pumps, the external ESP32 controller, power supplies, valves, cables, and tubing are separate purchases. Review current part availability and placements before ordering; follow the order folder's component-handling instructions.

## Full component reference

The [full BOM workbook](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/RheoBoard_PCB/RheoBoard_v1.05/BOM/BOM_RheoBoard_v1.05.xlsx) contains the component reference and substitution requirements. Use it when sourcing parts; use the matching assembly CSV files above for the complete no-pump order.

The older SMT-only BOM and CPL outside the JLCPCB order folder omit the five through-hole connectors. Do not mix those exports with the 142-position package.

[Earlier revisions](Versions).

**Next:** [PCB Design](PCB-Design).
