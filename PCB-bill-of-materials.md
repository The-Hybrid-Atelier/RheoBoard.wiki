# PCB bill of materials

License: CC BY-SA 4.0 — see [`LICENSE`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/LICENSE).

Order the current v1.05 board from the two purchasing files below. The archived v1 workbook is not the v1.05 order file.

## Current v1.05 files

1. Open the [complete parts workbook](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/RheoBoard_PCB/RheoBoard_v1.05/BOM/BOM_RheoBoard_v1.05.xlsx), `RheoBoard_PCB/RheoBoard_v1.05/BOM/BOM_RheoBoard_v1.05.xlsx`. It lists 146 fitted parts, including 140 SMT parts, with manufacturer numbers, sources, revision notes, and manual accessories.
2. Open the [JLCPCB SMT-only BOM](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/RheoBoard_PCB/RheoBoard_v1.05/BOM/BOM_RheoBoard_v1.05_JLCPCB.csv), `RheoBoard_PCB/RheoBoard_v1.05/BOM/BOM_RheoBoard_v1.05_JLCPCB.csv`. It lists 140 SMT parts. Use it with the [matching v1.05 placement file](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/RheoBoard_PCB/RheoBoard_v1.05/Manufacturing/CPL/CPL_RheoBoard_v1.05_JLCPCB_SMT.csv), `RheoBoard_PCB/RheoBoard_v1.05/Manufacturing/CPL/CPL_RheoBoard_v1.05_JLCPCB_SMT.csv`.

The Qwiic update adds U13 TCA9517ADGKR (C201698), C68/C69 100 nF (C14663), R82/R83 4.7 kΩ (C23162), and R84 10 kΩ (C25804). J9 connects the separately powered master. J1, J12, and J17 remain locally powered sensor ports. J3 provides local debug access. J18 and its mating housing and contacts have been removed from the workbook. The four bulk capacitors remain Panasonic EEEFK1H220P, 22 µF / 50 V. Earlier purchased-part selections are retained.

The six manually fitted parts are J2, J3, U8, U9, U10, and U11. U9 and U10 are valve headers. The external valves are listed separately on the workbook's Manual accessories tab. Mounting holes, test points, and open solder jumpers are PCB features, not purchased components.

Prices in the workbook are historical estimates retained only for unchanged selected parts. Blank prices are unquoted. The displayed subtotal is incomplete and is not an assembly quotation. Review exact part numbers and the new supplier placement preview before approving an order.

## Archived v1 workbook

The original v1 workbook is [`BOM_RheoboardV1_JLCSMT.xlsx`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/RheoBoard_PCB/RheoBoard_v1.05/Archive_v1_outputs/BOM/BOM_RheoboardV1_JLCSMT.xlsx), `RheoBoard_PCB/RheoBoard_v1.05/Archive_v1_outputs/BOM/BOM_RheoboardV1_JLCSMT.xlsx`. It is archived with the other v1 outputs. It is not the v1.05 order file.

## Supplier placement for the submitted v1 assembly

<img src="images/pcb-v1-corrected-placement.png" width="480" alt="JLCPCB corrected top placement for Rheoboard V1">

JLCPCB's corrected top placement for the submitted Rheoboard V1 assembly. Order 8815214A_Y73, SMT job SMT026093063736. The silkscreen in the image reads Rheoboard V1. This file is the supplier's placement interpretation for that order. A new v1.05 order requires a new placement preview matching the revised BOM and placement export.

**Next:** [PCB KiCad design](PCB-KiCad-design).
