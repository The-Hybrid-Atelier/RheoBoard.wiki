The current **RheoBoard v2 PCB** uses two ZR370 pumps and two external FA0520E valves connected at J8 and J9. Component designators and footprints are in the v2 Altium schematics and layout. [PCB Design](PCB-Design)

The ordering files below are for the earlier **v1.05** board only. For the DIY panel, see [Parts to buy](Parts-to-buy). For RheoPipette, see [Portable parts to buy](Portable-parts-to-buy).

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
