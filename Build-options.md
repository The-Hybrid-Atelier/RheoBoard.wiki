# Build options

License: CC BY-SA 4.0 — see [`LICENSE`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/LICENSE).

Choose one path. Each section below ends with the first page of that path.

## DIY

Build version 2, the flat 3D-printed panel. It is in progress. Open items are marked TODO in the assembly instructions. Version 1 is the archived laser-cut panel.

The DIY version uses two air pumps, one valve, an ESP32 with BLE, and a Qwiic MicroPressure sensor. On command, it runs a REP (retraction-extrusion pulse) and streams the pressure trace.

<img src="img/air-pump-4699/air-pump-4699.jpg" width="384" alt="Adafruit 4699 air pump">
<img src="img/air-valve-4663/air-valve-4663.jpg" width="384" alt="Adafruit 4663 air valve">
<img src="img/esp32-thing-plus/esp32-thing-plus.jpg" width="384" alt="ESP32 Thing Plus">
<img src="img/qwiic-micropressure/qwiic-micropressure.jpg" width="384" alt="Qwiic MicroPressure">

Version 2 uses a flat 3D-printed panel. There are no laser-cut parts. The version 1 laser-cut panel, certified by OSHWA as US002865, is in the Helpful group of the sidebar.

**Next:** [Parts to buy](Parts-to-buy).

## PCB

This is a separate KiCad 10 board: schematic, layout, libraries, Gerbers, assembly BOM, and pick-and-place. Everyday wall power is a 12 V plug. The board is a 1.6 mm, two-copper-layer layout. It is a prototype. The same firmware and RheoData notes apply to the DIY build, this PCB, and the portable version.

<img src="images/pcb-v1-corrected-placement.png" width="480" alt="JLCPCB corrected top placement for Rheoboard V1">

JLCPCB's corrected top placement for the submitted Rheoboard V1 assembly. Order 8815214A_Y73, SMT job SMT026093063736.

<img src="images/custom-pcb-block-diagram.png" width="576" alt="Custom PCB block diagram with the ESP32 Thing Plus">

Block diagram of that board. 12 V comes in at the top. The ESP32 Thing Plus sits in the center. The pressure sensor and Qwiic devices are on the left. The valve rail is 6 V and the pump rail is 4.5 V. This diagram is not a full v1.05 qualification.

**Next:** [PCB bill of materials](PCB-bill-of-materials).

## Portable

The same firmware and RheoData notes apply. USB uploads firmware to the SparkFun ESP32 Thing Plus. After upload, USB may be disconnected. Portable power is a [SparkFun Lithium Ion Battery 1500 mAh, IEC62133 certified (PRT-26059)](https://www.sparkfun.com/lithium-ion-battery-1500mah-iec62133-certified.html): nominal 3.7 V, and it plugs into that board's JST battery connector (schematic V_BATT, 4.2 V maximum).

<img src="img/esp32-thing-plus/esp32-thing-plus.jpg" width="384" alt="ESP32 Thing Plus">
<img src="img/battery-prt-26059/battery-prt-26059.jpg" width="384" alt="SparkFun Lithium Ion Battery PRT-26059">

**Next:** [Portable parts to buy](Portable-parts-to-buy).
