This is a separate KiCad 10 board: schematic, layout, libraries, Gerbers, assembly BOM, and pick-and-place. Everyday wall power is a 12 V plug. The board is a 1.6 mm, two-copper-layer layout. The current revision is v1.05, within repository version 1. It is a prototype. The sketch in [`firmware`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/code/firmware) is the RheoBoardOTS DIY controller. It is not a ready-to-run v1.05 PCB driver: that board uses the PCA9685 for pump and valve outputs and J19 for host GPIO button inputs. PCB control and button handling must be implemented and verified for that hardware.

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/v105-board-overview.png" width="900" alt="RheoBoard v1.05 top view: 109 by 126.4 mm, two copper layers, 1.6 mm thickness and regulated 12 V input">

Top view of the current v1.05 board, rendered from the KiCad design and its 3D models. See [PCB Design](PCB-Design) for the schematic and copper layout.

## v1.05 board overview

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/v105-board-perspective.png" width="1000" alt="Angled KiCad render of RheoBoard v1.05 with pump models, PCA9685 control, MPRLS pressure sensing and Qwiic host interface">

Angled view of the current v1.05 KiCad board with pump models U8/U11. The ESP32 Thing Plus and external valves are not pictured. Pumps are excluded from the 142-position assembly order package and are ordered separately. This is a design render, not a photograph of an assembled board; rail values are nominal schematic values. See [PCB Design](PCB-Design) for the schematic, copper layout, and board top view.

**Next:** [BOM](BOM).
