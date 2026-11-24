## v2 components

Key parts for one RheoBoard v2 are listed below. For the full component references, open the [main schematic](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/RheoBoard_PCB/RheoBoard_v2/Altium/MAIN.SchDoc) and [power schematic](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/RheoBoard_PCB/RheoBoard_v2/Altium/POWER.SchDoc) in the [Altium project](RheoBoard_v2-PCB-Design#v2-files-and-libraries).

| Component | Qty | Part | v2 reference |
| --- | ---: | --- | --- |
| Air pumps | 2 | ZR370-02PM, 4.5 V | `PUMP_1`, `PUMP_2` |
| External valves | 2 | FA0520E, 6 V | Connect to J8 and J9 |
| Valve connectors | 2 | B2B-XH-A, 2-pin JST XH | J8, J9 |
| Pressure sensor | 1 | MPRLS0025PA00001A | S1 |
| PWM controller | 1 | PCA9685PW,118 | U1 |
| Pump and valve regulators | 2 | TPS563203DRLR | U2 (4.5 V), U3 (6 V) |
| 3.3 V regulator | 1 | TPS56339DDCT | U4 |
| Pushbuttons | 4 | B3F-1020 | SW1–SW4 |

[v2 overview](RheoBoard_v2%28under-developing%29) · [v2 PCB Design](RheoBoard_v2-PCB-Design)
