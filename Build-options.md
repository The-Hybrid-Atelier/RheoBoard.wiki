The DIY controller is the [`RheoBoardOTS`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/code/firmware/RheoBoardOTS/RheoBoardOTS.ino) sketch in [`firmware`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/code/firmware). RheoData notes are in [`software`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/code/software).

## [RheoBoardOTS - DIY](RheoBoardOTS)

The current DIY hardware is the flat 3D-printed panel.

RheoBoardOTS - DIY uses two air pumps, one valve, an ESP32 with BLE, and a Qwiic MicroPressure sensor. On command, it runs a REP (retraction-extrusion pulse) and streams the pressure trace.

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/rheoboardots-labeled-overview.png?v=b43b52849bda" width="480" alt="Labeled overview of the RheoBoardOTS - DIY panel">

**Next:** [Parts to buy](Parts-to-buy).

## [RheoBoard v1.05 - PCB](RheoBoard_v1)

RheoBoard v1.05 is the current custom PCB prototype within repository version 1. The 109 × 126.4 mm board has two copper layers, is 1.6 mm thick, and takes regulated 12 V power. It provides two pump channels, two external-valve channels, an MPRLS pressure sensor, and a Qwiic interface to an external ESP32 Thing Plus controller.

The [RheoBoardOTS firmware](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/code/firmware) targets the DIY controller. The dedicated [RheoBoardPCB firmware](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/code/RheoBoardPCB) targets the original v1 PCB. Neither is a ready-to-run driver for v1.05, which uses PCA9685 pump/valve outputs and J19 host GPIO button inputs.

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/v105-board-perspective.png" width="1000" alt="Angled KiCad render of RheoBoard v1.05 with pump models, PCA9685 control, MPRLS pressure sensing and Qwiic host interface">

Perspective view of the current v1.05 board, rendered from its KiCad design and 3D models. Pumps U8/U11 are shown but are ordered separately. See [PCB Design](PCB-Design) for the schematic, copper layout, and board top view.

**Next:** [BOM](BOM).

## [RheoPipette - Portable](RheoPipette)

RheoData notes are on [Software](Software). The sketch on [Firmware](Firmware) is the RheoBoardOTS DIY controller. It is not the program for this portable setup. USB uploads firmware to the SparkFun ESP32 Thing Plus. After upload, USB may be disconnected. Portable power is a [SparkFun Lithium Ion Battery 1500 mAh, IEC62133 certified (PRT-26059)](https://www.sparkfun.com/lithium-ion-battery-1500mah-iec62133-certified.html): nominal 3.7 V, and it plugs into that board's JST battery connector (schematic V_BATT, 4.2 V maximum).

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/portable/rheopipette.jpg" width="480" alt="Current RheoPipette on a Socorex pipette">

This is the current RheoPipette. Print files are on [Portable parts to 3D print](Portable-parts-to-3D-print).

**Next:** [Portable parts to buy](Portable-parts-to-buy).
