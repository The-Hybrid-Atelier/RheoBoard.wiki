The current PCB is [RheoBoard v2](RheoBoard_v2%28under-developing%29). This page covers the earlier **v1.05 KiCad board**. It measures 109 × 126.4 mm and has two copper layers. Its thickness is 1.6 mm and it takes regulated 12 V power. It provides two pump channels, two external-valve channels, an MPRLS pressure sensor, and a Qwiic interface to an external ESP32 Thing Plus controller.

The [v1.05 order folder](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/RheoBoard_PCB/RheoBoard_v1.05/Manufacturing/JLCPCB) contains the matching fabrication ZIP, assembly BOM, placement file, and ordering guide. See [v1.05 assembly package](RheoBoard_v1.05-BOM#v105-assembly-package) for the included parts and separate purchases.

## v1.05 board overview

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/v105-board-perspective.png" width="1000" alt="Angled KiCad render of RheoBoard v1.05 with pump models, PCA9685 control, MPRLS pressure sensing and Qwiic host interface">

Angled view of the v1.05 KiCad board with pump models U8/U11. The ESP32 Thing Plus and external valves are not pictured. Pumps are excluded from the 142-position assembly order package and are ordered separately. This is a design render, not a photograph of an assembled board; rail values are nominal schematic values. See [v1.05 design files and diagrams](#v105-files-and-libraries).

## Schematic and board layout

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/pcb-v105-schematic-and-board.png" width="1200" alt="RheoBoard v1.05 schematic on the left and front-copper layout on the right">

v1.05 schematic on the left and front-copper layout on the right. See [v1.05 schematic blocks](#schematic) and [copper layout](#pcb-layout).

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

## Schematic

[Full schematic (PDF)](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/RheoBoard_PCB/RheoBoard_v1.05/Manufacturing/Drawings/RheoBoard_v1.05_schematic.pdf) · [Editable block diagram (SVG)](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/RheoBoard_PCB/RheoBoard_v1.05/images/custom-pcb-block-diagram-v105.svg)

<a id="overview"></a>

### Schematic overview

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/custom-pcb-block-diagram-v105.png" width="900" alt="RheoBoard v1.05 schematic overview showing regulated power rails, external ESP32 host, PCA9685 pump and valve control, MPRLS sensor, and J19 button connections">

<a id="power-1"></a>

### Power

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/v105-sch-power-5de8b1fd.png" width="900" alt="v1.05 power rails: 4.5 V, 5.4 V, and 3.3 V">

The TPS563203 regulators supply 4.5 V to the pumps, 5.4 V to the valves and 3.3 V to the logic. R60 (240 kΩ) and R74 (30 kΩ) set the nominal valve voltage.

### Input protection

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/v105-sch-input-5de8b1fd.png" width="640" alt="v1.05 input protection around U12">

Use regulated 12 V only at J2. U12 (TPS259472ARPWR) provides a 13.8 V clamp, a current limit of about 2 A and an 18 ms nominal soft start.

### Pump and valve drivers

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/v105-sch-drivers-5de8b1fd.png" width="900" alt="v1.05 pump drivers on 4.5 V and valve drivers on 5.4 V">

U7 (PCA9685) drives two pumps and two valves. PWM5 and PWM6 control the valves.

### Peripheral

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/v105-sch-peripheral-5de8b1fd.png" width="900" alt="v1.05 PCA9685, button header, and Qwiic connectors">

### Qwiic master interface

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/v105-sch-qwiic-5de8b1fd.png" width="900" alt="v1.05 Qwiic master interface, U13">

U13 (TCA9517ADGKR) connects the ESP32 host bus at J9 to the onboard 3.3 V sensor bus.

### Switch inputs

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/v105-sch-switch-5de8b1fd.png" width="720" alt="v1.05 switch inputs SW1 through SW4">

SW1–SW4 ground their J19 inputs when pressed. Host firmware handles each press.

### Pressure sensor

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/v105-sch-mprls-5de8b1fd.png" width="640" alt="v1.05 MPRLS U5 with U14 reset supervisor and C70">

U14 (TLV803EA29DBZR) holds the MPRLS sensor U5 in reset as the 3.3 V rail powers up.

## FA0520E valve holder

On **v1.05**, at **U9** or **U10**, use double-sided tape to attach the holder over the round hole beside the two-pin connector. Face the open end toward the board edge so the valve’s white head extends past it. Check tubing clearance before securing the valve.

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/cad/fa0520e-valve-holder-on-pcb-v105.png" width="960" alt="Top view of the v1.05 PCB locating U9 and U10, with an angled detail showing the empty holder at U9 and a simplified valve seated at U10 with its white head extending past the board edge.">

The same holder fits the FA0520E valves used on v2 and RheoBoardOTS DIY. It was designed in SolidCraft.

[Printable STL](https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/main/mechanical/valve-holder/FA0520E-valve-holder.stl) · [Print guide](https://github.com/The-Hybrid-Atelier/RheoBoard/wiki/Parts-to-3D-print#shared-fa0520e-valve-holder)

## PCB layout

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/v105-copper-routing.png" width="1000" alt="RheoBoard v1.05 front copper in red and back copper in blue, shown separately from the top with copper fills, traces, pads and drill openings">

Both copper layers are shown from the component side.

## Board top view

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/v105-board-overview.png" width="900" alt="RheoBoard v1.05 top view: 109 by 126.4 mm, two copper layers, 1.6 mm thickness and regulated 12 V input">

## Connectors

| v1.05 ref | Connector | Connection |
|---|---|---|
| J2 | PJ-082BH barrel jack | Regulated 12 V input |
| J9 | 4-pin JST SH | ESP32 Thing Plus host Qwiic (HOST_3V3, HOST_SDA, HOST_SCL) |
| J1, J12, J17 | 4-pin JST SH | Local Qwiic sensors, powered by onboard 3.3 V |
| J3 | 4-pin JST EH | Local debug bus (GND, 3.3 V, SDA, SCL) |
| J19 | 5-pin header | 1 GND · 2 VALVE1_IN · 3 VALVE2_IN · 4 PUMP1_IN · 5 PUMP2_IN |

## Outline and fabrication

109 × 126.4 mm · 1.6 mm thick · 2 copper layers

[Fabrication files](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/RheoBoard_PCB/RheoBoard_v1.05/Manufacturing) · [Assembly package and separate purchases](RheoBoard_v1.05-BOM#v105-assembly-package) · [Firmware compatibility](Firmware#firmware-compatibility)

**Next:** [v1.05 assembly package](RheoBoard_v1.05-BOM#v105-assembly-package).
