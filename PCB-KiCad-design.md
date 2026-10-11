This is the custom PCB for the RheoBoard_v1 build. It is a prototype, 1.6 mm thick, with two copper layers. The board carries the power supply, two pumps, two valves, an MPRLS pressure sensor, and Qwiic connectors. An ESP32 Thing Plus is the controller.

## KiCad projects

Open these in KiCad 10.

| Version | File | Use |
|---|---|---|
| v0.05 | [RheoBoard_Altium_Reimport.kicad_pro](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/RheoBoard_PCB/RheoBoard_v0.05-altium/RheoBoard_Altium_Reimport.kicad_pro) | KiCad import of Altium. Old version. |
| v1 | [RheoBoard_v1.kicad_pro](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/RheoBoard_PCB/RheoBoard_v1/RheoboardV1/RheoBoard_v1.kicad_pro) | Stable version. |
| v1.05 | [RheoBoard_v1.05.kicad_pro](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/RheoBoard_PCB/RheoBoard_v1.05/RheoboardV1/RheoBoard_v1.05.kicad_pro) | Newest version. |

v1.05 is the newest of these files. v1 is the stable file. v0.05 is a KiCad import of the older Altium design. [IMPORT_REPORT.txt](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/RheoBoard_PCB/RheoBoard_v0.05-altium/IMPORT_REPORT.txt) sits in that folder.

For the newest board, open [RheoBoard_v1.05.kicad_pro](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/RheoBoard_PCB/RheoBoard_v1.05/RheoboardV1/RheoBoard_v1.05.kicad_pro). [RheoBoard_v1.05.kicad_sch](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/RheoBoard_PCB/RheoBoard_v1.05/RheoboardV1/RheoBoard_v1.05.kicad_sch) is the root schematic. [RheoBoard_v1.05.kicad_pcb](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/RheoBoard_PCB/RheoBoard_v1.05/RheoboardV1/RheoBoard_v1.05.kicad_pcb) is the board. The stable project uses the same pattern: [RheoBoard_v1.kicad_sch](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/RheoBoard_PCB/RheoBoard_v1/RheoboardV1/RheoBoard_v1.kicad_sch) is the root schematic and [RheoBoard_v1.kicad_pcb](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/RheoBoard_PCB/RheoBoard_v1/RheoboardV1/RheoBoard_v1.kicad_pcb) is the board.

The other `.kicad_sch` files in each `RheoboardV1` folder are standalone block drawings: `1_Power`, `2_MCU`, `3_PERIPHERAL`, `4_MPRLS0025PA00001A`, and `5_Switch TCA9534`. They are not hierarchical sheets of the project. `3_MICROPROCESSOR.kicad_sch` and `Switch TCA9534.kicad_sch` are empty stubs.

Symbol, footprint, and 3D libraries sit beside the v1 project in [Symbol](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/RheoBoard_PCB/RheoBoard_v1/Symbol), [Footprint](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/RheoBoard_PCB/RheoBoard_v1/Footprint), and [3D](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/RheoBoard_PCB/RheoBoard_v1/3D). [RheoBoard_v1.05](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/RheoBoard_PCB/RheoBoard_v1.05) has those same three folders. Both footprint libraries name the gate-driver footprint `DBV0006A_N.kicad_mod` ([v1](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/RheoBoard_PCB/RheoBoard_v1/Footprint/DBV0006A_N.kicad_mod), [v1.05](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/RheoBoard_PCB/RheoBoard_v1.05/Footprint/DBV0006A_N.kicad_mod)).

## Blocks

The ESP32 Thing Plus is the controller drawn in the center of the block diagram. U5 is the MPRLS pressure sensor. Two pumps and two valves are the loads. Qwiic devices share the I2C connection with the sensor.

The block diagram shows a TCA9534 with the valves and a PCA9685 with the pumps. The v1 board fits both of those parts: U4 is TCA9534APWR and U7 is PCA9685. The v1.05 board leaves U4 off. On that board, U7, the PCA9685, drives the pumps and the valves.

## Power

Everyday wall power is a 12 V plug. It enters at J2, a PJ-082BH jack, on the v1 board and the v1.05 board. The schematic rails are +12V, +3V3, +4V5 for the pumps, and +6V for the valves.

## Connectors

J2 is the 12 V jack. On both boards, J1, J9, J12, and J17 are four-pin JST SH connectors, and J3 is a four-pin JST EH header.

On v1.05, J9 is the Qwiic master port to the ESP32 Thing Plus. J1, J12, and J17 are the powered Qwiic sensor ports. The v1.05 sheet labels J3 as the local debug bus: GND, onboard 3.3 V, SDA, and SCL. J19 is the five-pin button header on v1.05: pin 1 is GND, and pins 2 through 5 are SW1, SW2, SW3, and SW4. The saved v1 and v1.05 boards do not include a J18 service header.

## Outline and fabrication files

The outline on the saved v1 board and the saved v1.05 board is 109 × 126.4 mm. Each board file is 1.6 mm thick, with copper on F.Cu and B.Cu.

v1 Gerbers are in [Gerber](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/RheoBoard_PCB/RheoBoard_v1/Gerber). Drills are in [Drill](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/RheoBoard_PCB/RheoBoard_v1/Drill). Pick-and-place for that v1 board is [CPL.csv](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/RheoBoard_PCB/RheoBoard_v1/CPL/CPL.csv). Re-export those outputs from `RheoBoard_v1.kicad_pcb` after a layout change. The v1 assembly workbook is the archived file named on the [BOM](BOM) page. v1.05 fabrication files are in [Manufacturing](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/RheoBoard_PCB/RheoBoard_v1.05/Manufacturing).

## Block diagram

<img src="images/custom-pcb-block-diagram.png" width="576" alt="Custom PCB block diagram with the ESP32 Thing Plus">

12 V comes in at the top. The ESP32 Thing Plus sits in the center. The pressure sensor and Qwiic devices are on the left. The valve rail is marked 6 V. The pump rail is marked 4.5 V. The drawing shows the TCA9534 with the valves. On the v1.05 board, the PCA9685 drives those valves.

## Not on this page

Part lists and the submitted v1 placement picture are on [BOM](BOM). Firmware is the next page.

**Next:** [Firmware](Firmware).
