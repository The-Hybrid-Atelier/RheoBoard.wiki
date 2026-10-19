Shared code is the [`2P1V_Adafruit`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/code/firmware/2P1V_Adafruit/2P1V_Adafruit.ino) sketch in [`firmware`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/code/firmware) and the RheoData notes in [`software`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/code/software).

## [RheoBoardOTS - DIY](RheoBoardOTS)

The current DIY hardware is the flat 3D-printed panel.

RheoBoardOTS - DIY uses two air pumps, one valve, an ESP32 with BLE, and a Qwiic MicroPressure sensor. On command, it runs a REP (retraction-extrusion pulse) and streams the pressure trace.

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/diy-annotated.jpg" width="480" alt="Annotated photo of the RheoBoardOTS - DIY panel">

**Next:** [Parts to buy](Parts-to-buy).

## [RheoBoard_v1 - PCB](RheoBoard_v1)

This is a separate KiCad 10 board: schematic, layout, libraries, Gerbers, assembly BOM, and pick-and-place. Everyday wall power is a 12 V plug. The board is a 1.6 mm, two-copper-layer layout. It is a prototype.

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/pcb-schematic-and-v1-board.png" width="1200" alt="Left: block diagram, 12 V in, valves at 6 V, pumps at 4.5 V. Right: submitted Rheoboard V1 placement, order 8815214A_Y73 / SMT026093063736.">

Left is the block diagram (12 V in, valves at 6 V, pumps at 4.5 V). Right is the submitted Rheoboard V1 placement, order 8815214A_Y73 / SMT026093063736.

**Next:** [BOM](BOM).

## [RheoBoardPipette - Portable](RheoBoardPipette)

The same firmware and RheoData notes apply. USB uploads firmware to the SparkFun ESP32 Thing Plus. After upload, USB may be disconnected. Portable power is a [SparkFun Lithium Ion Battery 1500 mAh, IEC62133 certified (PRT-26059)](https://www.sparkfun.com/lithium-ion-battery-1500mah-iec62133-certified.html): nominal 3.7 V, and it plugs into that board's JST battery connector (schematic V_BATT, 4.2 V maximum).

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/portable/rheoboard-pipette.jpg" width="480" alt="Current RheoBoardPipette on a Socorex pipette">

This is the current RheoBoardPipette.

The CAD is in [`RheoBoardPipette_CAD`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/BuildYourOwn/RheoBoardPipette/RheoBoardPipette_CAD). The trays are for the ESP32 Thing Plus, the SparkFun Qwiic Button, and the SparkFun Qwiic MicroPressure. The button and the MicroPressure use the same tray file, because the boards are the same size. The holder files are on [Portable parts to 3D print](Portable-parts-to-3D-print).

**Next:** [Portable parts to buy](Portable-parts-to-buy).
