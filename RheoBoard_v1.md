This is a separate KiCad 10 board: schematic, layout, libraries, Gerbers, assembly BOM, and pick-and-place. Everyday wall power is a 12 V plug. The board is a 1.6 mm, two-copper-layer layout. The current revision is v1.05, within repository version 1. It is a prototype. The sketch in [`firmware`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/code/firmware) is the RheoBoardOTS DIY controller. It is not a ready-to-run v1.05 PCB driver: that board uses the PCA9685 for pump and valve outputs and J19 for host GPIO button inputs. PCB control and button handling must be implemented and verified for that hardware.

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/pcb-v105-schematic-and-board.png" width="720" alt="v1.05 schematic on the left and v1.05 board on the right">

Left is the current v1.05 schematic, including the 5.4 V valve rail and sensor-reset supervisor. Right is the current front-copper drawing. Images rendered October 29, 2026. See the [current schematic PDF](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/RheoBoard_PCB/RheoBoard_v1.05/Manufacturing/Drawings/RheoBoard_v1.05_schematic.pdf) and [current board drawing](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/RheoBoard_PCB/RheoBoard_v1.05/Manufacturing/Drawings/RheoBoard_v1.05_front_copper.pdf).

## v1.05 board overview

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/v105-board-perspective.png" width="1000" alt="Angled KiCad render of RheoBoard v1.05 with pump models, PCA9685 control, MPRLS pressure sensing and Qwiic host interface">

Angled view of the current v1.05 KiCad board with pump models U8/U11. The ESP32 Thing Plus and external valves are not pictured. Pumps are excluded from the 142-position assembly order package and are ordered separately. This is a design render, not a photograph of an assembled board; rail values are nominal schematic values. See [PCB Design](PCB-Design) for the schematic, copper layout, and board top view.

**Next:** [BOM](BOM).
