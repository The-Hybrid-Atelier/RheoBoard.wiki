Shared code is the [`2P1V_Adafruit`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/code/firmware/2P1V_Adafruit/2P1V_Adafruit.ino) sketch in [`code/firmware`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/code/firmware) and the RheoData notes in [`code/software`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/code/software). The three ways to build are:

- **RheoBoardOTS - DIY:** a flat 3D-printed PLA panel with two air pumps, one valve, an ESP32 with BLE, and a Qwiic MicroPressure sensor. There are no laser-cut parts in that build.
- **RheoBoard_v1 - PCB:** a separate KiCad 10 prototype. Everyday wall power is a 12 V plug. It uses the same shared firmware and RheoData notes.
- **RheoBoardPipette - Portable:** an ESP32 Thing Plus, a Qwiic MicroPressure sensor, and the SparkFun PRT-26059 battery (nominal 3.7 V, JST, schematic V_BATT 4.2 V max). The RheoBoardPipette - Portable 3D-printed parts are not in the repo yet. The packaging picture is a concept; dimensions are not measured.

Choose one path. The RheoBoardOTS - DIY and RheoBoardPipette - Portable sections repeat those pages, including their pictures. The RheoBoard_v1 - PCB section shows the block diagram and the submitted Rheoboard V1 placement. The separate pages stay: [Main (DIY)](Main-(DIY)), [Main (PCB)](Main-(PCB)), and [Main (Portable)](Main-(Portable)).

## RheoBoardOTS - DIY

The current DIY hardware is the flat 3D-printed panel. There are no laser-cut parts in that build.

RheoBoardOTS - DIY uses two air pumps, one valve, an ESP32 with BLE, and a Qwiic MicroPressure sensor. On command, it runs a REP (retraction-extrusion pulse) and streams the pressure trace.

<img src="images/diy-annotated.jpg" width="480" alt="Annotated photo of the RheoBoardOTS - DIY panel">

**Next:** [Parts to buy](Parts-to-buy).

## RheoBoard_v1 - PCB

This is a separate KiCad 10 board: schematic, layout, libraries, Gerbers, assembly BOM, and pick-and-place. Everyday wall power is a 12 V plug. The board is a 1.6 mm, two-copper-layer layout. It is a prototype.

<img src="images/pcb-schematic-and-v1-board.png" width="1200" alt="Left: block diagram, 12 V in, valves at 6 V, pumps at 4.5 V. Right: submitted Rheoboard V1 placement, order 8815214A_Y73 / SMT026093063736.">

Left is the block diagram (12 V in, valves at 6 V, pumps at 4.5 V). Right is the submitted Rheoboard V1 placement, order 8815214A_Y73 / SMT026093063736.

**Next:** [BOM](BOM).

## RheoBoardPipette - Portable

The same firmware and RheoData notes apply. USB uploads firmware to the SparkFun ESP32 Thing Plus. After upload, USB may be disconnected. Portable power is a [SparkFun Lithium Ion Battery 1500 mAh, IEC62133 certified (PRT-26059)](https://www.sparkfun.com/lithium-ion-battery-1500mah-iec62133-certified.html): nominal 3.7 V, and it plugs into that board's JST battery connector (schematic V_BATT, 4.2 V maximum).

<img src="images/portable-concept.jpg" width="960" alt="Packaging concept for a compact stack">

Packaging concept. Board, battery, and connector dimensions must be measured. There is no separate RheoBoardPipette - Portable enclosure in the repository.

**Next:** [Portable parts to buy](Portable-parts-to-buy).

License: CC BY-SA 4.0 — see [Certification](Certification).
