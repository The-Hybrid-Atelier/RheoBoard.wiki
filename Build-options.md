Shared code is the [`2P1V_Adafruit`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/code/firmware/2P1V_Adafruit/2P1V_Adafruit.ino) sketch in [`firmware`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/code/firmware) and the RheoData notes in [`software`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/code/software).

## [RheoBoardOTS - DIY](RheoBoardOTS)

The current DIY hardware is the flat 3D-printed panel.

RheoBoardOTS - DIY uses two air pumps, one valve, an ESP32 with BLE, and a Qwiic MicroPressure sensor. On command, it runs a REP (retraction-extrusion pulse) and streams the pressure trace.

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/diy-annotated.jpg" width="480" alt="Annotated photo of the RheoBoardOTS - DIY panel">

**Next:** [Parts to buy](Parts-to-buy).

## [RheoBoard_v1 - PCB](RheoBoard_v1)

This is a separate KiCad 10 board: schematic, layout, libraries, Gerbers, assembly BOM, and pick-and-place. Everyday wall power is a 12 V plug. The board is a 1.6 mm, two-copper-layer layout. The current revision is v1.05, within repository version 1. It is a prototype. The current sketch targets the DIY ATtiny1616 seesaw/L298N hardware. It is not a ready-to-run v1.05 PCB driver: that board uses the PCA9685 for pump and valve outputs and J19 for host GPIO button inputs. PCB control and button handling must be implemented and verified for that hardware.

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/pcb-v105-schematic-and-board.png" width="1200" alt="v1.05 schematic on the left and v1.05 board on the right">

Left is the current v1.05 schematic, including the 5.4 V valve rail and sensor-reset supervisor. Right is the current front-copper drawing. Images rendered October 29, 2026. See the [current schematic PDF](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/RheoBoard_PCB/RheoBoard_v1.05/Manufacturing/Drawings/RheoBoard_v1.05_schematic.pdf) and [current board drawing](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/RheoBoard_PCB/RheoBoard_v1.05/Manufacturing/Drawings/RheoBoard_v1.05_front_copper.pdf).

**Next:** [BOM](BOM).

## [RheoPipette - Portable](RheoPipette)

The shared code and RheoData notes are linked from [Firmware](Firmware) and [Software](Software). The supplied sketch expects the DIY seesaw and MPRLS hardware; compatibility with this portable setup is not established by those install steps. USB uploads firmware to the SparkFun ESP32 Thing Plus. After upload, USB may be disconnected. Portable power is a [SparkFun Lithium Ion Battery 1500 mAh, IEC62133 certified (PRT-26059)](https://www.sparkfun.com/lithium-ion-battery-1500mah-iec62133-certified.html): nominal 3.7 V, and it plugs into that board's JST battery connector (schematic V_BATT, 4.2 V maximum).

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/portable/rheopipette.jpg" width="480" alt="Current RheoPipette on a Socorex pipette">

This is the current RheoPipette. Print files are on [Portable parts to 3D print](Portable-parts-to-3D-print).

**Next:** [Portable parts to buy](Portable-parts-to-buy).
