# Build options

License: CC BY-SA 4.0 — see [`LICENSE`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/LICENSE).

The current build is the DIY panel below. The custom PCB is a separate prototype.

## DIY

Build version 2, the flat 3D-printed panel. It is in progress. Open items are marked TODO in the build guide. Version 1 is the archived laser-cut panel.

The DIY version uses two air pumps, one valve, an ESP32 with BLE, and a Qwiic MicroPressure sensor. On command, it runs a REP (retraction-extrusion pulse) and streams the pressure trace.

<img src="img/air-pump-4699/air-pump-4699.jpg" width="384" alt="Adafruit 4699 air pump">
<img src="img/air-valve-4663/air-valve-4663.jpg" width="384" alt="Adafruit 4663 air valve">
<img src="img/esp32-thing-plus/esp32-thing-plus.jpg" width="384" alt="ESP32 Thing Plus">
<img src="img/qwiic-micropressure/qwiic-micropressure.jpg" width="384" alt="Qwiic MicroPressure">

Version 2 uses a flat 3D-printed panel. There are no laser-cut parts. The version 1 laser-cut panel, certified by OSHWA as US002865, is in the Archive group of the sidebar.

**Next:** [Parts to buy](Parts-to-buy).

## Custom PCB

This is a separate KiCad 10 board: schematic, layout, libraries, Gerbers, assembly BOM, and pick-and-place. Everyday wall power is a 12 V plug. Open `RheoBoard_v1/RheoboardV1/1.kicad_pro` in KiCad 10. The board is a 1.6 mm, two-copper-layer layout. It is a prototype. The same firmware and RheoData notes apply to the DIY build, this PCB, and the portable version.

## Portable

The same firmware and RheoData notes apply. USB uploads firmware to the SparkFun ESP32 Thing Plus. After upload, USB may be disconnected. Portable power is a [SparkFun Lithium Ion Battery 1500 mAh, IEC62133 certified (PRT-26059)](https://www.sparkfun.com/lithium-ion-battery-1500mah-iec62133-certified.html): nominal 3.7 V, and it plugs into that board's JST battery connector (schematic V_BATT, 4.2 V maximum).

<img src="img/esp32-thing-plus/esp32-thing-plus.jpg" width="384" alt="ESP32 Thing Plus">
<img src="img/battery-prt-26059/battery-prt-26059.jpg" width="384" alt="SparkFun Lithium Ion Battery PRT-26059">
