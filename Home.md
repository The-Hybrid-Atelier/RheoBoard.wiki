**Welcome to the RheoBoard wiki.**

Maintained by [Charlie Vuong](https://charlie-vuong.com) (The Hybrid Atelier at UT Arlington).

<img src="images/home-versions.png" width="720" alt="(a) DIY version, (b) DIY enclosure concept, (c) PCB v1, (d) Portable">

Panel (d) is a packaging concept. Board, battery, and connector dimensions are not measured.

RheoBoard is open hardware for RheoMap, RheoData, and SlipAtlas. It is a pneumatic retraction-extrusion measurement tool. A REP (retraction-extrusion pulse) is the measurement, and a pressure sensor streams the trace. It is for makers, students, and researchers who can use the Arduino IDE and read a wiring diagram. Soldering is only needed if headers or actuator leads are not already fitted. It is not a medical or safety-critical device.

Shared code is the [`2P1V_Adafruit`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/code/firmware/2P1V_Adafruit/2P1V_Adafruit.ino) sketch in [`code/firmware`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/code/firmware) and the RheoData notes in [`code/software`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/code/software). Download, pairing, and how to start a REP are still TODO. The three ways to build are chosen on [Build options](Build-options):

- **DIY:** version 2, in progress, a flat 3D-printed PLA panel with two air pumps, one valve, an ESP32 with BLE, and a Qwiic MicroPressure sensor. The current build has no laser-cut parts. Version 1, the archived laser-cut panel, is the OSHWA-certified build, UID [US002865](https://certification.oshwa.org/us002865.html), certified 2026-10-08. Version 2 is not certified yet.
- **PCB:** a separate KiCad 10 prototype. Everyday wall power is a 12 V plug. It uses the same shared firmware and RheoData notes.
- **Portable:** an ESP32 Thing Plus, a Qwiic MicroPressure sensor, and the SparkFun PRT-26059 battery (nominal 3.7 V, JST, schematic V_BATT 4.2 V max). The portable 3D-printed parts are not in the repo yet. The packaging picture is a concept; dimensions are not measured.

## Kicking off a RheoBoard build

Ready to build? Start with [Build options](Build-options).

## License

Hardware designs are CERN-OHL-W-2.0. Firmware is MIT. Documentation is [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). The texts are in [`LICENSE`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/LICENSE).

<a href="https://certification.oshwa.org/us002865.html"><img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/oshwa-certification-mark-US002865-wide.svg" alt="OSHW certification mark US002865" height="48"></a>

Version 1 is certified open source hardware, UID [US002865](https://certification.oshwa.org/us002865.html) (certified 2026-10-08). Version 2, the 3D-printed build, is not certified yet.
