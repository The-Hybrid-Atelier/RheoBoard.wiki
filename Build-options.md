# Build options

License: CC BY-SA 4.0 — see [`LICENSE`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/LICENSE).

Claims below are already in [`README.md`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/README.md) and [`RheoBoard_PCB/README.md`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/RheoBoard_PCB/README.md). The DIY build comes first. The custom PCB comes second.

## DIY

Start with the [step-by-step DIY build guide](Assembly-instructions).

The DIY version uses two air pumps, one valve, an ESP32 with BLE, and a Qwiic MicroPressure sensor. On command, it runs a REP (retraction-extrusion pulse) and streams the pressure trace.

The current panel files are version 1 ([laser-cut panel](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/laser-cut/README.md)). A future enclosure concept — STEP exports and photos — is in [`BuildYourOwn/cad/encloser/`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/BuildYourOwn/cad/encloser); the editable source and print files are not in the repo yet.

## Custom PCB

[`RheoBoard_PCB/`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/RheoBoard_PCB) is a separate KiCad 10 board: schematic, layout, libraries, Gerbers, assembly BOM, and pick-and-place. The firmware in `BuildYourOwn/software/` drives the DIY module build. Read [`RheoBoard_PCB/README.md`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/RheoBoard_PCB/README.md) before ordering boards.

From that README: this is a separate board from the DIY module build in `BuildYourOwn/`. The ESP32 firmware in `BuildYourOwn/software/` drives that DIY rig. This PCB does not yet have its own sketch in the repository. Open `RheoBoard_v1/RheoboardV1/1.kicad_pro` in KiCad 10. The board is a 1.6 mm, two-copper-layer layout. This board is a prototype.
