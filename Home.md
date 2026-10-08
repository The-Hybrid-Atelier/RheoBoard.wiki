# RheoBoard

### A low-cost pneumatic rheometer for RheoMap, RheoData, and SlipAtlas

Maintained by [Charlie Vuong](https://charlie-vuong.com) (The Hybrid Atelier at UT Arlington).

<img src="https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/main/BuildYourOwn/images/teaser.jpg" alt="RheoBoard assembled bench prototype" width="480">

RheoBoard is open hardware for pneumatic retraction-extrusion measurements. The DIY version uses
two air pumps, one valve, an ESP32 with BLE, and a Qwiic MicroPressure sensor. On command, it runs
a REP (retraction-extrusion pulse) and streams the pressure trace.

## Where to start the build

[Assembly instructions](https://github.com/The-Hybrid-Atelier/RheoBoard/wiki/Assembly-instructions)

## Community

[Community](https://github.com/The-Hybrid-Atelier/RheoBoard/wiki/Community)

## Start here

1. [Step-by-step DIY build guide](https://github.com/The-Hybrid-Atelier/RheoBoard/wiki/Assembly-instructions)
2. [Custom PCB](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/RheoBoard_PCB/README.md)

## DIY version

Supporting instructions:

- [Hardware and bill of materials](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/hardware/README.md)
- [3D-printed panel and enclosure](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/BuildYourOwn/cad/encloser)
- [Electronic wiring](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/BuildYourOwn/hardware/electronic-wiring)
- [Tube wiring](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/BuildYourOwn/hardware/tube-wiring)
- [Firmware and OSC API](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/BuildYourOwn/software)
- [Sensing-tube CAD](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/BuildYourOwn/cad/connector)

> **Build status:** Version 2 uses a 3D-printed PLA panel and enclosure; print files and notes are in
> [`BuildYourOwn/cad/encloser/`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/BuildYourOwn/cad/encloser). There are no laser-cut parts.
> Version 1 (laser-cut panel) is OSHWA-certified open source hardware, UID
> [US002865](https://certification.oshwa.org/us002865.html); version 2 is not certified yet.

## Custom PCB

[`RheoBoard_PCB/`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/RheoBoard_PCB) is a separate KiCad 10 board: schematic, layout, libraries,
Gerbers, assembly BOM, and pick-and-place. The firmware in `BuildYourOwn/software/` drives the
DIY module build. Read [`RheoBoard_PCB/README.md`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/RheoBoard_PCB/README.md) before ordering boards.

## Documentation

- [Specifications](https://github.com/The-Hybrid-Atelier/RheoBoard/wiki/Specifications)
- [Safety](https://github.com/The-Hybrid-Atelier/RheoBoard/wiki/Safety)
- [FAQ](https://github.com/The-Hybrid-Atelier/RheoBoard/wiki/FAQ)
- [Versions](https://github.com/The-Hybrid-Atelier/RheoBoard/wiki/Versions)
- [Certification](https://github.com/The-Hybrid-Atelier/RheoBoard/wiki/Certification)
- [Contributing](https://github.com/The-Hybrid-Atelier/RheoBoard/wiki/Contributing)

Pages still to be written:

- [Assembly packets](https://github.com/The-Hybrid-Atelier/RheoBoard/wiki/Assembly-packets)
- [Tools](https://github.com/The-Hybrid-Atelier/RheoBoard/wiki/Tools)
- [Mods](https://github.com/The-Hybrid-Atelier/RheoBoard/wiki/Mods)
- [Troubleshooting](https://github.com/The-Hybrid-Atelier/RheoBoard/wiki/Troubleshooting)
- [Logo](https://github.com/The-Hybrid-Atelier/RheoBoard/wiki/Logo)
- [Acknowledgements](https://github.com/The-Hybrid-Atelier/RheoBoard/wiki/Acknowledgements)
- [Kit vendors](https://github.com/The-Hybrid-Atelier/RheoBoard/wiki/Kit-vendors)
- [Community](https://github.com/The-Hybrid-Atelier/RheoBoard/wiki/Community)
- [Citation](https://github.com/The-Hybrid-Atelier/RheoBoard/wiki/Citation)
- [Assembly video](https://github.com/The-Hybrid-Atelier/RheoBoard/wiki/Assembly-video)

Linked statements already in the repository:

- [PCB has no firmware](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/RheoBoard_PCB/README.md)
- [Connector meshes without an editable source](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/cad/connector/README.md)
- [Enclosure STEP without an editable source](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/cad/encloser/README.md)

## Repository layout

```text
BuildYourOwn/
├── README.md              Step-by-step DIY build guide
├── hardware/              BOM, wiring, tube diagram, datasheets
├── cad/                   3D-printed panel and enclosure; sensing-tube CAD
├── archive/               Version 1 laser-cut panel (archived)
├── software/              ESP32 firmware and API (DIY build)
└── images/                Project and component photos

docs/                      Specifications, safety, FAQ, and pages still to be written
RheoBoard_PCB/             KiCad board, fabrication files, and board notes
CHANGELOG.md               Public version notes
CONTRIBUTING.md            How to contribute
okh-RheoBoard.yml          Open Know-How metadata
LICENSE                    Project license notices and texts
```

## License

All license notices are consolidated in [`LICENSE`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/LICENSE):

- Hardware designs: CERN-OHL-W-2.0
- Firmware: MIT
- Documentation: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

Third-party parts, photos, datasheets, and libraries remain under their original terms; sources
are listed in [`BuildYourOwn/images/README.md`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/images/README.md) and
[`BuildYourOwn/hardware/references/README.md`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/hardware/references/README.md).

<a href="https://certification.oshwa.org/us002865.html"><img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/oshwa-certification-mark-US002865-wide.svg" alt="OSHW certification mark US002865" height="48"></a>

RheoBoard version 1 is certified open source hardware by the Open Source Hardware Association,
UID [US002865](https://certification.oshwa.org/us002865.html) (certified 2026-10-08); its docs are
at the [`v1` tag](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/v1). Version 2, the 3D-printed build on `main`, is not certified yet. See
[Certification](https://github.com/The-Hybrid-Atelier/RheoBoard/wiki/Certification). Machine-readable
project metadata and the current version are in [`okh-RheoBoard.yml`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/okh-RheoBoard.yml).

If you build or distribute a derived unit, do not imply that it is manufactured, sold, warranted,
or endorsed by the original designer.
