The current custom PCB revision is v1.05, within repository version 1: a prototype, 1.6 mm thick, with two copper layers. The board carries the power supply, two pumps, two valves, an MPRLS pressure sensor, and Qwiic connectors. The ESP32 Thing Plus is the master controller, and it connects over Qwiic.

## v1.05 board visuals

These views are generated from the current v1.05 KiCad board and its 3D models. The top view shows the component layout; the angled view shows the board with pump models U8/U11. The ESP32 Thing Plus and external valves are not pictured. Pumps are excluded from the 142-position assembly order package and are ordered separately.

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/v105-board-overview.png" width="900" alt="RheoBoard v1.05 top view: 109 by 126.4 mm, two copper layers, 1.6 mm thickness and regulated 12 V input">

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/v105-board-perspective.png" width="1000" alt="Angled KiCad render of RheoBoard v1.05 with pump models, PCA9685 control, MPRLS pressure sensing and Qwiic host interface">

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/v105-copper-routing.png" width="1000" alt="RheoBoard v1.05 front copper in red and back copper in blue, shown separately from the top with copper fills, traces, pads and drill openings">

The copper views use the same top-facing orientation; the back layer is not mirrored. These are design renders, not photographs of an assembled board. Rail values are nominal schematic values.

## Which project to open

Open these in KiCad 10.

| Version | File | Use |
|---|---|---|
| v0.05 | [RheoBoard_Altium_Reimport.kicad_pro](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/RheoBoard_PCB/RheoBoard_v0.05-altium/RheoBoard_Altium_Reimport.kicad_pro) | KiCad import of Altium. Old version. |
| v1 | [RheoBoard_v1.kicad_pro](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/RheoBoard_PCB/RheoBoard_v1/RheoboardV1/RheoBoard_v1.kicad_pro) | Earlier native KiCad design. |
| v1.05 | [RheoBoard_v1.05.kicad_pro](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/RheoBoard_PCB/RheoBoard_v1.05/RheoBoard_v1.05/RheoBoard_v1.05.kicad_pro) | Current prototype revision. |

## Overview

The diagrams show the ESP32 controller, pressure sensing, Qwiic devices, pumps, valves, and power supplies.

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/custom-pcb-block-diagram.png" width="576" alt="RheoBoard system overview with the ESP32 Thing Plus, pressure sensor, Qwiic devices, pumps, and valves">

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/custom-pcb-block-diagram-v105.png" width="576" alt="RheoBoard block diagram showing power supplies, controller interface, sensor, pumps, valves, and buttons">

[Editable diagram (SVG)](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/RheoBoard_PCB/images/custom-pcb-block-diagram-v105.svg).

## Schematic

These blocks are exported directly from the RheoBoard v1.05 KiCad schematic, including the 5.4 V valve rail and U14/C70 sensor reset. For the full sheet, use the [current schematic PDF](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/RheoBoard_PCB/RheoBoard_v1.05/Manufacturing/Drawings/RheoBoard_v1.05_schematic.pdf) or the editable sheet, [RheoBoard_v1.05.kicad_sch](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/RheoBoard_PCB/RheoBoard_v1.05/RheoBoard_v1.05/RheoBoard_v1.05.kicad_sch). That project has one sheet. The v1 folder still has older standalone drawings. Those are not the pictures on this page.

### Power

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/v105-sch-power-5de8b1fd.png" width="900" alt="Current v1.05 power rails: 4.5 V, 5.4 V, and 3.3 V">

`1_Power`. The current rails are +4V5 for pumps, +5V4 for valves, and +3V3 for logic. The valve divider uses R60 = 240 kΩ and R74 = 30 kΩ, for a nominal 5.4 V output. J2, the PJ-082BH jack, is the 12 V input.

### Input protection

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/v105-sch-input-5de8b1fd.png" width="640" alt="v1.05 input protection around U12">

`Input Protection`. U12 is the TPS259472ARPWR on VIN_RAW. The note on the sheet says regulated 12 V only, a 13.8 V clamp, about 2 A current limit, and about 18 ms soft start.

### Pump and valve drivers

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/v105-sch-drivers-5de8b1fd.png" width="900" alt="Current v1.05 pump drivers on 4.5 V and valve drivers on 5.4 V">

`2_Pump / Valve Drivers`. Two pump channels run from +4V5. Two valve channels run from +5V4 (nominal 5.4 V).

### Peripheral

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/v105-sch-peripheral-5de8b1fd.png" width="900" alt="v1.05 PCA9685, button header, and Qwiic connectors">

`3_PERIPHERAL`. U7, the PCA9685, is on this block with J19 and the Qwiic connectors J9, J1, J12, and J17.

J1, J12, and J17 share the local I2C bus and onboard +3V3 supply with the sensor. J9 is the host-side port across U13; it carries HOST_3V3, HOST_SDA, and HOST_SCL and is not interchangeable with the local sensor ports.

The v1 board fits both U4 and U7. The v1.05 sheet removes U4. On that board, U7, the PCA9685, drives the pumps and the valves.

| Board | U4 | U7 |
|---|---|---|
| v1 | TCA9534APWR | PCA9685 |
| v1.05 | Removed | PCA9685; valve outputs on PWM5/PWM6 |

### Qwiic master interface

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/v105-sch-qwiic-5de8b1fd.png" width="900" alt="v1.05 Qwiic master interface, U13">

`Qwiic Master Interface`. U13 is the TCA9517ADGKR between the onboard 3.3 V bus and the host bus from the ESP32 Thing Plus.

### Switch inputs

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/v105-sch-switch-5de8b1fd.png" width="720" alt="v1.05 switch inputs SW1 through SW4">

`4_Switch Inputs`. SW1–SW4 pull the J19 signal inputs to GND when pressed. J19 pins 2–5 are VALVE1_IN, VALVE2_IN, PUMP1_IN, and PUMP2_IN, respectively. They are host GPIO inputs; their behavior depends on controller firmware, and they do not directly interrupt actuator power.

### Pressure sensor

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/v105-sch-mprls-5de8b1fd.png" width="640" alt="Current v1.05 MPRLS U5 with U14 reset supervisor and C70">

`5_Pressure Sensor`. U5 is the MPRLS pressure sensor. U14 (TLV803EA29DBZR) and C70 sit inside this block, above U5, on +3V3; U14 drives U5 RES to hold the sensor in reset during supply startup.

## Power

| Rail | Use |
|---|---|
| +12V | 12 V wall plug. Enters at J2, a PJ-082BH jack, on the v1 board and the v1.05 board. |
| +4V5 | Pump rail. |
| +5V4 | Current v1.05 valve rail, nominal 5.4 V; the earlier v1 design used +6V. |
| +3V3 | Logic rail on the schematic. |

Voltages in the table are nominal schematic values.

## Connectors

| Ref | Boards | Connector | Role |
|---|---|---|---|
| J2 | v1 and v1.05 | PJ-082BH jack | 12 V jack |
| J1 | v1 and v1.05 | four-pin JST SH | On v1.05, powered Qwiic sensor port |
| J9 | v1 and v1.05 | four-pin JST SH | On v1.05, Qwiic master port to the ESP32 Thing Plus |
| J12 | v1 and v1.05 | four-pin JST SH | On v1.05, powered Qwiic sensor port |
| J17 | v1 and v1.05 | four-pin JST SH | On v1.05, powered Qwiic sensor port |
| J3 | v1 and v1.05 | four-pin JST EH header | On the v1.05 sheet, local debug bus: GND, onboard 3.3 V, SDA, and SCL |
| J19 | v1.05 only | five-pin button header | Pin 1 is GND. Pins 2 through 5 are SW1, SW2, SW3, and SW4. |

The saved v1 and v1.05 boards do not include a J18 service header.

## Which project to open

| Version | Project | Root schematic | Board |
|---|---|---|---|
| v1 | [RheoBoard_v1.kicad_pro](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/RheoBoard_PCB/RheoBoard_v1/RheoboardV1/RheoBoard_v1.kicad_pro) | [RheoBoard_v1.kicad_sch](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/RheoBoard_PCB/RheoBoard_v1/RheoboardV1/RheoBoard_v1.kicad_sch) | [RheoBoard_v1.kicad_pcb](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/RheoBoard_PCB/RheoBoard_v1/RheoboardV1/RheoBoard_v1.kicad_pcb) |
| v1.05 | [RheoBoard_v1.05.kicad_pro](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/RheoBoard_PCB/RheoBoard_v1.05/RheoBoard_v1.05/RheoBoard_v1.05.kicad_pro) | [RheoBoard_v1.05.kicad_sch](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/RheoBoard_PCB/RheoBoard_v1.05/RheoBoard_v1.05/RheoBoard_v1.05.kicad_sch) | [RheoBoard_v1.05.kicad_pcb](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/RheoBoard_PCB/RheoBoard_v1.05/RheoBoard_v1.05/RheoBoard_v1.05.kicad_pcb) |

The other `.kicad_sch` files in the v1 `RheoboardV1` folder are not hierarchical sheets of that project. v1.05 has only `RheoBoard_v1.05.kicad_sch`.

| File | What it is |
|---|---|
| `1_Power` | Standalone block drawing |
| `2_MCU` | I2C-controller drawing (TCA9534 and PCA9685) |
| `3_PERIPHERAL` | Standalone block drawing |
| `4_MPRLS0025PA00001A` | Standalone block drawing |
| `5_Switch TCA9534` | Standalone block drawing |
| `3_MICROPROCESSOR.kicad_sch` | Empty stub |
| `Switch TCA9534.kicad_sch` | Empty stub |

- Symbol, footprint, and 3D libraries sit beside the v1 project in [Symbol](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/RheoBoard_PCB/RheoBoard_v1/Symbol), [Footprint](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/RheoBoard_PCB/RheoBoard_v1/Footprint), and [3D](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/RheoBoard_PCB/RheoBoard_v1/3D).
- [RheoBoard_v1.05](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/RheoBoard_PCB/RheoBoard_v1.05) has those same three folders.
- The earlier v1 footprint library includes [DBV0006A_N.kicad_mod](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/RheoBoard_PCB/RheoBoard_v1/Footprint/DBV0006A_N.kicad_mod). That file is not in the current v1.05 footprint library.

## Outline and fabrication

| Item | Detail |
|---|---|
| Outline on the saved v1 board and the saved v1.05 board | 109 × 126.4 mm |
| Each board file | 1.6 mm thick, copper on F.Cu and B.Cu |
| v1 Gerbers | [Gerber](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/RheoBoard_PCB/RheoBoard_v1/Gerber) |
| v1 drills | [Drill](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/RheoBoard_PCB/RheoBoard_v1/Drill) |
| v1 pick-and-place | [CPL.csv](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/RheoBoard_PCB/RheoBoard_v1/CPL/CPL.csv) |
| v1 assembly workbook | The v1 file named on the [BOM](BOM) page |
| v1.05 fabrication files | [Manufacturing](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/RheoBoard_PCB/RheoBoard_v1.05/Manufacturing) |

After a v1.05 design change, refresh its manufacturing files from `RheoBoard_v1.05.kicad_pcb` after review, and retain the verified JLCPCB placement-rotation corrections when updating the CPL. The earlier v1 outputs belong to the earlier design.

## Not on this page

- Part lists and the submitted v1 placement picture are on [BOM](BOM).
- Firmware is the next page. The sketch there is the RheoBoardOTS DIY controller. It is not a ready-to-run v1.05 PCB driver: that board uses the PCA9685 for pump and valve outputs and J19 for host GPIO button inputs. PCB control and button handling must be implemented and verified for that hardware.

**Next:** [Firmware](Firmware).
