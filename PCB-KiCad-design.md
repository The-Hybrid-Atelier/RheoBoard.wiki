Open [`RheoBoard_PCB/RheoBoard_v1/RheoboardV1/RheoBoard_v1.kicad_pro`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/RheoBoard_PCB/RheoBoard_v1/RheoboardV1/RheoBoard_v1.kicad_pro) in KiCad 10.

- `RheoBoard_v1.kicad_sch` is the root schematic.
- `RheoBoard_v1.kicad_pcb` is the board. It is a prototype, 1.6 mm, with two copper layers.
- Symbol, footprint, and 3D sources sit beside the project in `RheoBoard_PCB/RheoBoard_v1/Symbol/`, `RheoBoard_PCB/RheoBoard_v1/Footprint/`, and `RheoBoard_PCB/RheoBoard_v1/3D/`.

The other `.kicad_sch` files in `RheoboardV1/` are separate block drawings (power, MCU, peripheral, MPRLS, and the TCA9534 switch). They are not hierarchical sheets of `RheoBoard_v1.kicad_pro`. `3_MICROPROCESSOR.kicad_sch` and `Switch TCA9534.kicad_sch` are empty stubs.

Everyday wall power for this board is a 12 V plug. Shared firmware is in [`code/firmware/`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/code/firmware).

Gerbers for that v1 board are in `RheoBoard_PCB/RheoBoard_v1/Gerber/`. Drills are in `RheoBoard_PCB/RheoBoard_v1/Drill/`. The v1 assembly workbook is the archived file named on the [BOM](BOM) page. Pick-and-place for that v1 board is `RheoBoard_PCB/RheoBoard_v1/CPL/CPL.csv`. Re-export those outputs from `RheoBoard_v1.kicad_pcb` after any layout change.

Both footprint libraries name the gate-driver footprint `DBV0006A_N.kicad_mod`. The retained Altium import is `RheoBoard_PCB/RheoBoard_v0.05-altium/RheoBoard_Altium_Reimport.kicad_pro`, with `IMPORT_REPORT.txt` in that folder.

## v1.05 project

The v1.05 project file is [`RheoBoard_PCB/RheoBoard_v1.05/RheoboardV1/RheoBoard_v1.05.kicad_pro`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/RheoBoard_PCB/RheoBoard_v1.05/RheoboardV1/RheoBoard_v1.05.kicad_pro). Its main schematic is `RheoBoard_v1.05.kicad_sch` and its board is `RheoBoard_v1.05.kicad_pcb`. The other schematic files beside them are retained standalone block references or stubs, not the project hierarchy.

That revision is an untested hardware revision. It is not approved for repeated production. The saved v1.05 board file is 1.6 mm thick, with copper on F.Cu and B.Cu. The saved comparison records the same outline, 109 × 126.4 mm, and two copper layers. U7 PCA9685 drives the pumps and the valves. U4 TCA9534 is removed. J19 is the five-pin button header. The redundant J18 service header has been removed. J3 remains the four-pin local debug header, and J9 remains the Qwiic master port. The repository DIY sketch is not verified compatible with this actuator interface.

## Block diagram

<img src="images/custom-pcb-block-diagram.png" width="576" alt="Custom PCB block diagram with the ESP32 Thing Plus">

The custom-board block diagram shows 12 V in, the ESP32 Thing Plus, the Qwiic and I2C devices, a 6 V valve rail, and a 4.5 V pump rail. 12 V comes in at the top. The ESP32 Thing Plus sits in the center. The pressure sensor and Qwiic devices are on the left. This diagram is not a full v1.05 qualification.

**Next:** [Code](Code).
