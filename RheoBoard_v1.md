The current PCB is [RheoBoard v2](PCB-Design). This page covers the earlier **v1.05 KiCad board**. It measures 109 × 126.4 mm and has two copper layers. Its thickness is 1.6 mm and it takes regulated 12 V power. It provides two pump channels, two external-valve channels, an MPRLS pressure sensor, and a Qwiic interface to an external ESP32 Thing Plus controller.

The [v1.05 order folder](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/RheoBoard_PCB/RheoBoard_v1.05/Manufacturing/JLCPCB) contains the matching fabrication ZIP, assembly BOM, placement file, and ordering guide. See [v1.05 assembly package](BOM#v105-assembly-package) for the included parts and separate purchases.

## v1.05 board overview

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/v105-board-perspective.png" width="1000" alt="Angled KiCad render of RheoBoard v1.05 with pump models, PCA9685 control, MPRLS pressure sensing and Qwiic host interface">

Angled view of the v1.05 KiCad board with pump models U8/U11. The ESP32 Thing Plus and external valves are not pictured. Pumps are excluded from the 142-position assembly order package and are ordered separately. This is a design render, not a photograph of an assembled board; rail values are nominal schematic values. See [v1.05 design files and diagrams](PCB-Design#v105-files-and-libraries).

## Schematic and board layout

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/pcb-v105-schematic-and-board.png" width="1200" alt="RheoBoard v1.05 schematic on the left and front-copper layout on the right">

v1.05 schematic on the left and front-copper layout on the right. See [v1.05 schematic blocks](PCB-Design#schematic) and [copper layout](PCB-Design#pcb-layout).

**Next:** [v1.05 assembly package](BOM#v105-assembly-package).
