The current custom PCB revision is v1.05, within repository version 1: a prototype, 1.6 mm thick, with two copper layers. The board carries power regulation, drivers for two pumps and two external valves, an MPRLS pressure sensor, and Qwiic connectors. The ESP32 Thing Plus is the master controller, and it connects over Qwiic.

## v1.05 files and libraries

Open `RheoBoard_v1.05.kicad_pro` in KiCad 10. The project uses one schematic sheet.

| Item | File or folder |
|---|---|
| KiCad project | [RheoBoard_v1.05.kicad_pro](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/RheoBoard_PCB/RheoBoard_v1.05/RheoBoard_v1.05/RheoBoard_v1.05.kicad_pro) |
| Schematic | [RheoBoard_v1.05.kicad_sch](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/RheoBoard_PCB/RheoBoard_v1.05/RheoBoard_v1.05/RheoBoard_v1.05.kicad_sch) |
| PCB layout | [RheoBoard_v1.05.kicad_pcb](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/RheoBoard_PCB/RheoBoard_v1.05/RheoBoard_v1.05/RheoBoard_v1.05.kicad_pcb) |
| Symbol library | [Symbol/](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/RheoBoard_PCB/RheoBoard_v1.05/Symbol) |
| Footprint library | [Footprint/](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/RheoBoard_PCB/RheoBoard_v1.05/Footprint) |
| 3D models | [3D/](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/RheoBoard_PCB/RheoBoard_v1.05/3D) |

[Earlier revisions](Versions).

## Overview

The original system overview shows the ESP32 controller, pressure sensing, Qwiic devices, pumps, valves, and power supplies.

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/custom-pcb-block-diagram.png" width="900" alt="Original RheoBoard system overview with ESP32 Thing Plus, pressure sensor, Qwiic devices, pumps, valves, and power supplies">

This picture uses the earlier v1 circuit labels. In v1.05, the PCA9685 drives both pumps and valves, the valve rail is nominally 5.4 V, and all three regulators are TPS563203 devices. The schematic below shows the current circuit.

## Schematic

The detailed circuit blocks below are exported directly from the RheoBoard v1.05 KiCad schematic, including the 5.4 V valve rail and U14/C70 sensor reset. For the full sheet, use the [current schematic PDF](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/RheoBoard_PCB/RheoBoard_v1.05/Manufacturing/Drawings/RheoBoard_v1.05_schematic.pdf) or the editable sheet, [RheoBoard_v1.05.kicad_sch](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/RheoBoard_PCB/RheoBoard_v1.05/RheoBoard_v1.05/RheoBoard_v1.05.kicad_sch). The project has one schematic sheet.

### Schematic overview

This block diagram summarizes the v1.05 power rails, host interface, actuator drivers, pressure sensor, and button connections.

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/custom-pcb-block-diagram-v105.png" width="900" alt="RheoBoard v1.05 schematic overview showing regulated power rails, external ESP32 host, PCA9685 pump and valve control, MPRLS sensor, and J19 button connections">

[Editable overview diagram (SVG)](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/RheoBoard_PCB/images/custom-pcb-block-diagram-v105.svg).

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

U7, the PCA9685, drives the pumps and valves; the valve outputs use PWM5/PWM6.

### Qwiic master interface

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/v105-sch-qwiic-5de8b1fd.png" width="900" alt="v1.05 Qwiic master interface, U13">

`Qwiic Master Interface`. U13 is the TCA9517ADGKR between the onboard 3.3 V bus and the host bus from the ESP32 Thing Plus.

### Switch inputs

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/v105-sch-switch-5de8b1fd.png" width="720" alt="v1.05 switch inputs SW1 through SW4">

`4_Switch Inputs`. SW1–SW4 pull the J19 signal inputs to GND when pressed. J19 pins 2–5 are VALVE1_IN, VALVE2_IN, PUMP1_IN, and PUMP2_IN, respectively. They are host GPIO inputs; their behavior depends on controller firmware, and they do not directly interrupt actuator power.

### Pressure sensor

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/v105-sch-mprls-5de8b1fd.png" width="640" alt="Current v1.05 MPRLS U5 with U14 reset supervisor and C70">

`5_Pressure Sensor`. U5 is the MPRLS pressure sensor. U14 (TLV803EA29DBZR) and C70 sit inside this block, above U5, on +3V3; U14 drives U5 RES to hold the sensor in reset during supply startup.

## FA0520E valve holder

On the v1.05 board, the two valve positions are marked **VALVE U9** and **VALVE U10** on the component side. Place one holder at each position you use. The flat base sits over the round hole beside the two-pin connector. Face the open side toward the board edge so the valve’s white plastic head and tubing ports extend past it.

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/cad/fa0520e-valve-holder-on-pcb-v105.png" width="960" alt="Top view of the v1.05 PCB locating U9 and U10, with an angled detail showing the empty holder at U9 and a valve seated at U10 with its white head extending past the board edge.">

The illustration shows the printed holder at both positions and a simplified FA0520E at U10. The four stops locate the metal frame on three sides. Use double-sided tape under the flat base and check the valve and tubing clearance before securing the valve to the holder.

All RheoBoard PCB revisions and RheoBoardOTS DIY share the same [three-sided holder](https://github.com/The-Hybrid-Atelier/RheoBoard/wiki/Parts-to-3D-print#shared-fa0520e-valve-holder).

**[Download the SolidCraft 0.30.1 project (.sc)](https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/main/mechanical/valve-holder/FA0520E-valve-holder.sc)** · [STEP model](https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/main/mechanical/valve-holder/FA0520E-valve-holder.step) · [Printable STL](https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/main/mechanical/valve-holder/FA0520E-valve-holder.stl)

## PCB layout

The front and back copper views are exported from the current v1.05 KiCad board. Both use the same top-facing orientation; the back layer is not mirrored.

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/v105-copper-routing.png" width="1000" alt="RheoBoard v1.05 front copper in red and back copper in blue, shown separately from the top with copper fills, traces, pads and drill openings">

## Board top view

The v1.05 component layout rendered with its 3D models. The ESP32 Thing Plus and external valves are not pictured. Pumps U8/U11 are shown, but are excluded from the 142-position assembly order package and are ordered separately. This is a design render, not a photograph of an assembled board.

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/v105-board-overview.png" width="900" alt="RheoBoard v1.05 top view: 109 by 126.4 mm, two copper layers, 1.6 mm thickness and regulated 12 V input">

## Power

| Rail | Use |
|---|---|
| +12V | Regulated 12 V input at J2, a PJ-082BH jack. |
| +4V5 | Pump rail. |
| +5V4 | Valve rail, nominal 5.4 V. |
| +3V3 | Logic rail on the schematic. |

Voltages in the table are nominal schematic values.

## Connectors

| Ref | Connector | Role |
|---|---|---|
| J2 | PJ-082BH jack | 12 V jack |
| J1 | four-pin JST SH | Powered Qwiic sensor port |
| J9 | four-pin JST SH | Qwiic master port to the ESP32 Thing Plus |
| J12 | four-pin JST SH | Powered Qwiic sensor port |
| J17 | four-pin JST SH | Powered Qwiic sensor port |
| J3 | four-pin JST EH header | Local debug bus: GND, onboard 3.3 V, SDA, and SCL |
| J19 | five-pin button header | Pin 1 is GND. Pins 2 through 5 are SW1, SW2, SW3, and SW4. |

The v1.05 board does not include a J18 service header.

## Outline and fabrication

| Item | Detail |
|---|---|
| Board outline | 109 × 126.4 mm |
| Board stackup | 1.6 mm thick, copper on F.Cu and B.Cu |
| v1.05 fabrication files | [Manufacturing](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/RheoBoard_PCB/RheoBoard_v1.05/Manufacturing) |
| Complete assembly order package | [JLCPCB order folder](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/RheoBoard_PCB/RheoBoard_v1.05/Manufacturing/JLCPCB): matching fabrication ZIP and 142-position BOM/CPL; pumps excluded |

After a v1.05 design change, refresh its manufacturing files from `RheoBoard_v1.05.kicad_pcb` after review, and retain the verified JLCPCB placement-rotation corrections when updating the CPL.

**Next:** [Firmware compatibility](Firmware#firmware-compatibility). Check the board revision before selecting a sketch.
