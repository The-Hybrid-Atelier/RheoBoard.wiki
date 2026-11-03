RheoBoard v1.05 is the current custom PCB prototype within repository version 1. The 109 × 126.4 mm board has two copper layers, is 1.6 mm thick, and takes regulated 12 V power. It provides two pump channels, two external-valve channels, an MPRLS pressure sensor, and a Qwiic interface to an external ESP32 Thing Plus controller.

The [RheoBoardOTS firmware](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/code/firmware) targets the DIY controller. The dedicated [RheoBoardPCB firmware](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/code/RheoBoardPCB) targets the original v1 PCB. Neither is a ready-to-run driver for v1.05, which uses PCA9685 pump/valve outputs and J19 host GPIO button inputs.

The [v1.05 order folder](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/RheoBoard_PCB/RheoBoard_v1.05/Manufacturing/JLCPCB) contains the matching fabrication ZIP, assembly BOM, placement file, and ordering guide. See [BOM](BOM) for the included parts and separate purchases.

## v1.05 board overview

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/v105-board-perspective.png" width="1000" alt="Angled KiCad render of RheoBoard v1.05 with pump models, PCA9685 control, MPRLS pressure sensing and Qwiic host interface">

Angled view of the current v1.05 KiCad board with pump models U8/U11. The ESP32 Thing Plus and external valves are not pictured. Pumps are excluded from the 142-position assembly order package and are ordered separately. This is a design render, not a photograph of an assembled board; rail values are nominal schematic values. See [PCB Design](PCB-Design) for the schematic, copper layout, and board top view.

## Schematic and board layout

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/pcb-v105-schematic-and-board.png" width="1200" alt="RheoBoard v1.05 schematic on the left and front-copper layout on the right">

v1.05 schematic on the left and front-copper layout on the right. See [PCB Design](PCB-Design) for individual schematic blocks and layout details.

**Next:** [BOM](BOM).
