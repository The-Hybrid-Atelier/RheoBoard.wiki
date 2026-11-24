**RheoBoard v2** is the current custom PCB. The assembled and tested board is marked `RheoBoard_V2`. It drives two ZR370 pumps and two external FA0520E valves and measures pressure with an onboard MicroPressure sensor.

**[Download the v2 Altium project (ZIP)](https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/main/RheoBoard_PCB/RheoBoard_v2/RheoBoard_v2-Altium.zip)** · [Browse the design files](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/RheoBoard_PCB/RheoBoard_v2/Altium)

## Connectors

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/pcb-v2-connector-locations.png" width="960" alt="Component-side map of RheoBoard v2 showing the 12 V jack, Qwiic ports, headers, pumps, valve connectors and pressure sensor">

| Board reference | Connection | Pins |
| --- | --- | --- |
| J6 | 12 V DC input | 5.5 × 2.1 mm barrel jack, center positive |
| J1, J3, J4, J5 | Qwiic | 1 GND · 2 +3.3 V · 3 SDA · 4 SCL |
| J2 | Header on the same I²C bus | 1 GND · 2 +3.3 V · 3 SDA · 4 SCL |
| J7 | Four button signals | 1 Pump 2 · 2 Pump 1 · 3 Valve 1 · 4 Valve 2 |
| J8, J9 | External valve 1 and valve 2, respectively | 1 +6 V · 2 switched return |
| `PUMP_1`, `PUMP_2` | Pump 1 and pump 2, respectively | 1 +4.5 V · 2 switched return |

## PCB layout

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/pcb-v2-copper-layers.png" width="1100" alt="Top and bottom copper of the RheoBoard v2 Altium layout, with the RheoBoard_V2 board marking visible">

The two-layer board measures **136.04 × 88.34 mm**. Both copper layers are shown from the component side.

## Schematic

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/pcb-v2-circuit-overview.png" width="960" alt="RheoBoard v2 circuit diagram showing the three power rails, I²C devices and four pump and valve outputs">

### Power and actuator control

| Regulator | Nominal rail | Supplies |
| --- | --- | --- |
| U2 · TPS563203 | 4.5 V | Two pumps and the PCA9685 (U1) |
| U3 · TPS563203 | 6 V | Two external valves |
| U4 · TPS56339 | 3.3 V | Pressure sensor and Qwiic bus |

The PCA9685 uses the 7-bit I²C address **`0x55`**. PWM14 drives pump 1, PWM15 drives pump 2, PWM4 drives valve 1 (J8) and PWM5 drives valve 2 (J9). [Firmware compatibility](Firmware#firmware-compatibility)

### Pressure sensor

S1 is a Honeywell MPRLS0025PA00001A, a **25 psi absolute** pressure sensor. It shares SDA and SCL with the Qwiic connectors and runs from the 3.3 V rail.

### FA0520E valve holder

The FA0520E valves connect to J8 and J9. Print one holder per valve and seat the white head at the open end. The holder was designed in SolidCraft.

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/cad/ots/FA0520E_valve_holder_with_valve.png" width="640" alt="Angled and top views of the FA0520E valve seated in its three-sided holder">

[Printable STL](https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/main/mechanical/valve-holder/FA0520E-valve-holder.stl) · [Print guide](Parts-to-3D-print#shared-fa0520e-valve-holder)

## v2 Altium project

Extract the [project ZIP](https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/main/RheoBoard_PCB/RheoBoard_v2/RheoBoard_v2-Altium.zip) and open `RheoBoard_v2/Altium/RheoBoard_v2.PrjPcb` in Altium Designer. Keep the files in the same folder.

| File | Contents |
| --- | --- |
| [MAIN.SchDoc](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/RheoBoard_PCB/RheoBoard_v2/Altium/MAIN.SchDoc) | Controller, sensor, pump and valve circuits |
| [POWER.SchDoc](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/RheoBoard_PCB/RheoBoard_v2/Altium/POWER.SchDoc) | Input protection and the three power rails |
| [RheoBoard_v2.PcbDoc](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/RheoBoard_PCB/RheoBoard_v2/Altium/RheoBoard_v2.PcbDoc) | Board outline, components and routing |
| [RheoBoard_v2.IntLib](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/RheoBoard_PCB/RheoBoard_v2/Altium/RheoBoard_v2.IntLib) | Integrated symbol and footprint library |
| [RheoBoard_v2.SchDoc](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/RheoBoard_PCB/RheoBoard_v2/Altium/RheoBoard_v2.SchDoc) | System overview. Eight linked images are missing from the original sheet. |

## Earlier revisions

<a id="v105-files-and-libraries"></a>

[v1.05 KiCad files](RheoBoard_v1#v105-files-and-libraries) · [v1.05 schematics and board layout](RheoBoard_v1#schematic) · [v1.05 connector pinout](RheoBoard_v1#connectors) · [Revision history](Versions#earlier-revisions)
