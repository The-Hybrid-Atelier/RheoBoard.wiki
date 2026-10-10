# RheoBoard

**Welcome to the RheoBoard wiki.**

Maintained by [Charlie Vuong](https://charlie-vuong.com) (The Hybrid Atelier at UT Arlington).

<img src="https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/main/BuildYourOwn/images/teaser.jpg" alt="RheoBoard assembled bench prototype" width="384">

RheoBoard is an open-hardware pneumatic rheometer for RheoMap, RheoData, and SlipAtlas. Two air pumps and one valve run a retraction-extrusion pulse (REP). A pressure sensor streams the trace. The current build is a flat 3D-printed panel. There are no laser-cut parts.

RheoBoard is open hardware for pneumatic retraction-extrusion measurements. The DIY version uses two air pumps, one valve, an ESP32 with BLE, and a Qwiic MicroPressure sensor. On command, it runs a REP (retraction-extrusion pulse) and streams the pressure trace.

Bench research and teaching instrument for characterizing the pneumatic pressure response of soft/viscous samples. Built and operated by makers, students, and researchers comfortable with the Arduino IDE and reading wiring diagrams. Soldering is only needed when headers or actuator leads are not already fitted. Not a medical or safety-critical device.

## Kicking off a RheoBoard build

Ready to build? Start with [Build options](Build-options).

## License

Hardware designs are CERN-OHL-W-2.0. Firmware is MIT. Documentation is [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). The texts are in [`LICENSE`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/LICENSE).

<a href="https://certification.oshwa.org/us002865.html"><img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/oshwa-certification-mark-US002865-wide.svg" alt="OSHW certification mark US002865" height="48"></a>

Version 1 is certified open source hardware, UID [US002865](https://certification.oshwa.org/us002865.html) (certified 2026-10-08). Version 2, the 3D-printed build, is not certified yet.
