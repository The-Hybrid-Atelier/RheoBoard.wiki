This is a separate KiCad 10 board: schematic, layout, libraries, Gerbers, assembly BOM, and pick-and-place. Everyday wall power is a 12 V plug. Shared firmware is in [`firmware`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/code/firmware). The board is a 1.6 mm, two-copper-layer layout. The current revision is v1.05, within repository version 1. It is a prototype. The current sketch targets the DIY ATtiny1616 seesaw/L298N hardware. It is not a ready-to-run v1.05 PCB driver: that board uses the PCA9685 for pump and valve outputs and J19 for host GPIO button inputs. PCB control and button handling must be implemented and verified for that hardware.

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/pcb-v105-schematic-and-board.png" width="720" alt="v1.05 schematic on the left and v1.05 board on the right">

Left is the schematic and right is the board in an October 25, 2026 v1.05 snapshot, before the valve-rail and reset-supervisor updates. See the [current schematic PDF](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/RheoBoard_PCB/RheoBoard_v1.05/Manufacturing/Drawings/RheoBoard_v1.05_schematic.pdf) and [current board drawing](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/RheoBoard_PCB/RheoBoard_v1.05/Manufacturing/Drawings/RheoBoard_v1.05_front_copper.pdf).

**Next:** [BOM](BOM).
