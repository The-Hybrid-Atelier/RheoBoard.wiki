**[RheoBoard v2](RheoBoard_v2%28under-developing%29)** is the current custom PCB. The assembled and tested board is marked `RheoBoard_V2`. It drives two ZR370 pumps and two external FA0520E valves and measures pressure with an onboard MicroPressure sensor.

[Earlier v1.05 KiCad design](RheoBoard_v1.05-PCB-Design)

<a id="v2-altium-project"></a>

## v2 files and libraries

**[Download the v2 Altium project (ZIP)](https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/main/RheoBoard_PCB/RheoBoard_v2/RheoBoard_v2-Altium.zip)** · [Browse the design files](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/RheoBoard_PCB/RheoBoard_v2/Altium) · [v2 bill of materials](BOM#v2-components)

Extract the ZIP and open `RheoBoard_v2/Altium/RheoBoard_v2.PrjPcb` in Altium Designer. Keep the schematics, layout and library in the same folder.

| Item | File |
| --- | --- |
| Altium project | [RheoBoard_v2.PrjPcb](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/RheoBoard_PCB/RheoBoard_v2/Altium/RheoBoard_v2.PrjPcb) |
| Controller, sensor and actuator schematic | [MAIN.SchDoc](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/RheoBoard_PCB/RheoBoard_v2/Altium/MAIN.SchDoc) |
| Power schematic | [POWER.SchDoc](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/RheoBoard_PCB/RheoBoard_v2/Altium/POWER.SchDoc) |
| System overview (eight original linked images are missing) | [RheoBoard_v2.SchDoc](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/RheoBoard_PCB/RheoBoard_v2/Altium/RheoBoard_v2.SchDoc) |
| PCB layout | [RheoBoard_v2.PcbDoc](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/RheoBoard_PCB/RheoBoard_v2/Altium/RheoBoard_v2.PcbDoc) |
| Symbols and footprints | [RheoBoard_v2.IntLib](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/RheoBoard_PCB/RheoBoard_v2/Altium/RheoBoard_v2.IntLib) |
| Board STEP model | [RheoBoard_v2.step](https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/main/RheoBoard_PCB/RheoBoard_v2/3D/RheoBoard_v2.step) · [3D preview](https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/main/RheoBoard_PCB/RheoBoard_v2/Previews/RheoBoard_v2-STEP.png) |

## Schematic

Select a circuit detail to see the v2 symbols and wiring at full size.

[Power schematic](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/RheoBoard_PCB/RheoBoard_v2/Altium/POWER.SchDoc) · [Controller, sensor and driver schematic](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/RheoBoard_PCB/RheoBoard_v2/Altium/MAIN.SchDoc) · [Editable overview diagram (SVG)](https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/pcb-v2-circuit-overview.svg)

<a id="overview"></a>

### Schematic overview

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/pcb-v2-circuit-overview.png" width="960" alt="RheoBoard v2 power rails, I²C devices and pump and valve control channels">

<a id="power-and-actuator-control"></a>
<a id="power-1"></a>

### Power

[<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/v2-sch-power.png" width="1000" alt="U2, U3 and U4 regulator circuits for the 4.5 V, 6 V and 3.3 V rails">](https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/v2-sch-power.png)

| Regulator | Nominal output | Supplies |
| --- | --- | --- |
| U2 · TPS563203 | 4.5 V | Two pump motors and the PCA9685 controller |
| U3 · TPS563203 | 6 V | Two external valves |
| U4 · TPS56339 | 3.3 V | Pressure sensor and Qwiic bus |

### Input protection

[<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/v2-sch-input.png" width="540" alt="J6 input jack, series P-channel MOSFET D8 and gate protection around D9 and R28">](https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/v2-sch-input.png)

Regulated 12 V enters at J6. D8 provides reverse-polarity protection. D9, a 5.1 V Zener, limits the voltage between D8’s gate and source.

### Pump and valve drivers

[<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/v2-sch-drivers.png" width="950" alt="Pump and valve driver circuits showing the PCA9685 output signals, switching MOSFETs and load connections">](https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/v2-sch-drivers.png)

| Load | U1 PWM channel | Switching MOSFET | Board connection |
| --- | --- | --- | --- |
| Pump 1 | 14 | D21 | `PUMP_1` |
| Pump 2 | 15 | D20 | `PUMP_2` |
| Valve 1 | 4 | D15 | J8 |
| Valve 2 | 5 | D14 | J9 |

### Peripheral

[<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/v2-sch-peripheral.png" width="840" alt="U1 PCA9685 peripheral circuit with I²C address straps and PWM outputs">](https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/v2-sch-peripheral.png)

U1 is a PCA9685 PWM controller at 7-bit I²C address **`0x55`**. Channels 0–3 control the onboard LEDs. [Firmware compatibility](Firmware#firmware-compatibility)

### Qwiic master interface

[<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/v2-sch-qwiic.png" width="780" alt="Four Qwiic connectors and J2 on the shared 3.3 V I²C bus">](https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/v2-sch-qwiic.png)

The external controller shares SDA and SCL with U1 and the pressure sensor through J1, J3, J4 or J5. Header J2 exposes the same bus. R3 and R4 are the 10 kΩ pull-ups to 3.3 V for SCL and SDA.

### Switch inputs

[<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/v2-sch-switch-inputs.png" width="960" alt="Switch input circuits for the two pumps and two valves">](https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/v2-sch-switch-inputs.png)

J7 carries SW4 (pump 2) on pin 1, SW2 (pump 1) on pin 2, SW1 (valve 1) on pin 3 and SW3 (valve 2) on pin 4.

### Pressure sensor

[<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/v2-sch-sensor.png" width="700" alt="S1 MicroPressure sensor with I²C connections and reset and end-of-conversion test points">](https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/v2-sch-sensor.png)

S1 is a Honeywell MPRLS0025PA00001A, a **25 psi absolute** pressure sensor on the 3.3 V I²C bus. TP1 exposes reset and TP2 exposes the end-of-conversion signal.

## FA0520E valve holder

The FA0520E valves connect to J8 and J9. Print one holder per valve and seat the white head at the open end. The holder was designed in SolidCraft.

<a href="https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/main/RheoBoard_PCB/RheoBoard_v2/Previews/fa0520e-valve-holder-on-pcb-v2.png"><img src="https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/main/RheoBoard_PCB/RheoBoard_v2/Previews/fa0520e-valve-holder-on-pcb-v2.png" width="960" alt="J8 and J9 on the v2 board, beside the empty FA0520E holder and one valve seated in it"></a>

[Printable STL](https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/main/mechanical/valve-holder/FA0520E-valve-holder.stl) · [Print guide](Parts-to-3D-print#shared-fa0520e-valve-holder)

## PCB layout

<a href="https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/main/RheoBoard_PCB/RheoBoard_v2/Previews/v2-copper-routing.png"><img src="https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/main/RheoBoard_PCB/RheoBoard_v2/Previews/v2-copper-routing.png" width="1000" alt="Top copper in red and bottom copper in blue, both viewed from the component side at the same scale"></a>

Top and bottom copper are shown at the same scale, both viewed from the component side.

## Board top view

<a href="https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/main/RheoBoard_PCB/RheoBoard_v2/Previews/v2-board-overview.png"><img src="https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/main/RheoBoard_PCB/RheoBoard_v2/Previews/v2-board-overview.png" width="900" alt="Component-side view of the 136.04 × 88.34 mm RheoBoard v2 with the two pumps and valve connectors"></a>

<details>
<summary>Angled assembly view</summary>

<a href="https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/main/RheoBoard_PCB/RheoBoard_v2/Previews/v2-board-perspective.png"><img src="https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/main/RheoBoard_PCB/RheoBoard_v2/Previews/v2-board-perspective.png" width="1000" alt="Angled view of RheoBoard v2 showing the two pumps and external valve connectors J8 and J9"></a>

</details>

## Connectors

[Connector location map](https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/pcb-v2-connector-locations.png)

| Board reference | Connection | Pins |
| --- | --- | --- |
| J6 | 12 V DC input | 5.5 × 2.1 mm barrel jack, center positive |
| J1, J3, J4, J5 | Qwiic | 1 GND · 2 +3.3 V · 3 SDA · 4 SCL |
| J2 | Header on the same I²C bus | 1 GND · 2 +3.3 V · 3 SDA · 4 SCL |
| J7 | Four button signals | 1 Pump 2 · 2 Pump 1 · 3 Valve 1 · 4 Valve 2 |
| J8, J9 | External valve 1 and valve 2, respectively | 1 +6 V · 2 switched return |
| `PUMP_1`, `PUMP_2` | Pump 1 and pump 2, respectively | 1 +4.5 V · 2 switched return |

## Outline and fabrication

**136.04 × 88.34 mm** · **2 copper layers**. The [Altium PCB file](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/RheoBoard_PCB/RheoBoard_v2/Altium/RheoBoard_v2.PcbDoc) contains the board outline and routing.

[Gerber layers](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/RheoBoard_PCB/RheoBoard_v2/Manufacturing/Gerber) · [NC drill files](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/RheoBoard_PCB/RheoBoard_v2/Manufacturing/NC-Drill) · [Bare-board preview](https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/main/RheoBoard_PCB/RheoBoard_v2/Previews/RheoBoard_v2-Gerber.png)

## Earlier revisions

<a id="v105-files-and-libraries"></a>

[v1.05 KiCad files](RheoBoard_v1.05-PCB-Design#v105-files-and-libraries) · [v1.05 schematics and board layout](RheoBoard_v1.05-PCB-Design#schematic) · [v1.05 connector pinout](RheoBoard_v1.05-PCB-Design#connectors) · [Revision history](Versions#earlier-revisions)
