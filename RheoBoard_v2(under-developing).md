**RheoBoard v2** is the current custom PCB. This assembled and tested revision drives two ZR370 pumps and two external FA0520E valves and reads an onboard MicroPressure sensor. The two-layer board measures 136.04 × 88.34 mm and is marked `RheoBoard_V2`.

## v2 board overview

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/pcb-v2-connector-locations.png" width="960" alt="Component-side view showing the 12 V jack at J6, both pump positions, the valve outputs at J8 and J9, the pressure sensor and the Qwiic ports">

Connect regulated 12 V at J6. Valve 1 plugs into J8 and valve 2 into J9. The external controller shares the sensor’s 3.3 V I²C bus through the Qwiic ports. [Connector pinouts](RheoBoard_v2-PCB-Design#connectors)

## Schematic and board layout

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/pcb-v2-circuit-overview.png" width="920" alt="Block diagram showing how the 12 V input supplies three regulated rails and how the I²C controller drives the pumps and valves">

[Altium project download](RheoBoard_v2-PCB-Design#v2-files-and-libraries) · [Circuit diagrams](RheoBoard_v2-PCB-Design#schematic) · [Top and bottom copper](RheoBoard_v2-PCB-Design#pcb-layout)

[Bill of materials](BOM#v2-components) · [Earlier PCB revisions, including v1.05](Versions#earlier-revisions)
