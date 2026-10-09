# Build options

License: CC BY-SA 4.0 — see [`LICENSE`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/LICENSE).

The DIY build comes first and the custom PCB comes second, matching [`README.md`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/README.md). Board details are in [`RheoBoard_PCB/README.md`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/RheoBoard_PCB/README.md).

## DIY

Build version 2 on `main` (flat 3D-printed panel). It is in progress, and [Step 01](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/README.md#step-01-assemble-the-platform) of the build guide has TODOs. Version 1 is at the [`v1` tag](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/v1).

Start with the [step-by-step DIY build guide](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/README.md).

The DIY version uses two air pumps, one valve, an ESP32 with BLE, and a Qwiic MicroPressure sensor. On command, it runs a REP (retraction-extrusion pulse) and streams the pressure trace.

<img src="img/air-pump-4699/air-pump-4699.jpg" width="80" alt="Adafruit 4699 air pump">
<img src="img/air-valve-4663/air-valve-4663.jpg" width="80" alt="Adafruit 4663 air valve">
<img src="img/esp32-thing-plus/esp32-thing-plus.jpg" width="80" alt="ESP32 Thing Plus">
<img src="img/qwiic-micropressure/qwiic-micropressure.jpg" width="80" alt="Qwiic MicroPressure">

Version 2 uses a flat 3D-printed panel ([print files and notes](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/cad/encloser/README.md)). There are no laser-cut parts. The version 1 laser-cut panel, certified by OSHWA as US002865, is archived in [`BuildYourOwn/archive/laser-cut-v1/`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/BuildYourOwn/archive/laser-cut-v1).

## Custom PCB

[`RheoBoard_PCB/`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/RheoBoard_PCB) is a separate KiCad 10 board: schematic, layout, libraries, Gerbers, assembly BOM, and pick-and-place. Everyday wall power for this board is a 12 V plug. Read [`RheoBoard_PCB/README.md`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/RheoBoard_PCB/README.md) before ordering boards.

From that README: this is a separate board from the DIY module build in `BuildYourOwn/`. The firmware in [`firmware/`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/firmware) and the RheoData notes in [`software/`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/software/README.md) apply to the DIY build, this PCB, and the portable version. Open `RheoBoard_v1/RheoboardV1/1.kicad_pro` in KiCad 10. The board is a 1.6 mm, two-copper-layer layout. This board is a prototype.

## Portable

The same firmware and RheoData notes apply. USB uploads firmware to the SparkFun ESP32 Thing Plus. After upload, USB may be disconnected. Portable power is a [SparkFun Lithium Ion Battery 1500 mAh, IEC62133 certified (PRT-26059)](https://www.sparkfun.com/lithium-ion-battery-1500mah-iec62133-certified.html): nominal 3.7 V, and it plugs into that board's JST battery connector (schematic V_BATT, 4.2 V maximum).

<img src="img/esp32-thing-plus/esp32-thing-plus.jpg" width="120" alt="ESP32 Thing Plus">
<img src="img/battery-prt-26059/battery-prt-26059.jpg" width="120" alt="SparkFun Lithium Ion Battery PRT-26059">
