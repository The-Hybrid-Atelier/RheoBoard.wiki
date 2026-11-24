The DIY controller is the [`RheoBoardOTS`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/code/firmware/RheoBoardOTS/RheoBoardOTS.ino) sketch in [`firmware`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/code/firmware). RheoData notes are in [`software`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/code/software).

## [RheoBoardOTS - DIY](RheoBoardOTS)

The current DIY hardware is the flat 3D-printed panel.

RheoBoardOTS - DIY uses two air pumps, one valve, an ESP32 with BLE, and a Qwiic MicroPressure sensor. On command, it runs a REP (retraction-extrusion pulse) and streams the pressure trace.

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/rheoboardots-labeled-overview.png?v=b43b52849bda" width="480" alt="Labeled overview of the RheoBoardOTS - DIY panel">

**Next:** [Parts to buy](Parts-to-buy).

## [RheoBoard v2 - PCB](RheoBoard_v2%28under-developing%29)

The assembled and tested v2 board has two pump channels and connectors for two external valves. Look for the `RheoBoard_V2` marking on the PCB.

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/pcb-v2-connector-locations.png" width="700" alt="RheoBoard v2 component side with the pump positions and valve connectors marked">

[Bill of materials](BOM#v2-components) · [PCB Design](RheoBoard_v2-PCB-Design) · [Earlier PCB revisions](Versions#earlier-revisions)

## [RheoPipette - Portable](RheoPipette)

RheoData notes are on [Software](Software). The sketch on [Firmware](Firmware) is the RheoBoardOTS DIY controller. It is not the program for this portable setup. USB uploads firmware to the SparkFun ESP32 Thing Plus. After upload, USB may be disconnected. Portable power is a [SparkFun Lithium Ion Battery 1500 mAh, IEC62133 certified (PRT-26059)](https://www.sparkfun.com/lithium-ion-battery-1500mah-iec62133-certified.html): nominal 3.7 V, and it plugs into that board's JST battery connector (schematic V_BATT, 4.2 V maximum).

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/portable/rheopipette.jpg" width="480" alt="Current RheoPipette on a Socorex pipette">

This is the current RheoPipette. Print files are on [Portable parts to 3D print](Portable-parts-to-3D-print).

**Next:** [Portable parts to buy](Portable-parts-to-buy).
