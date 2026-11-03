Choose the tools for your build. Parts and consumables are listed on [Parts to buy](Parts-to-buy), [Portable parts to buy](Portable-parts-to-buy), and the PCB [BOM](BOM).

## RheoBoardOTS - DIY

- A 3D printer and slicer, or access to a printing service, for [Parts to 3D print](Parts-to-3D-print).
- Flush cutters for zip ties, wire strippers, and a small screwdriver for screw terminals.
- A multimeter for continuity and voltage checks.
- Soldering iron and solder only if headers or actuator leads are not already fitted.
- A computer and data-capable micro-USB cable.
- Arduino IDE 2.x and its Serial Monitor, plus git for the manual ThingPlusBLEOSC library install. Follow [Install firmware](Firmware#install).

## RheoPipette - Portable

- A printer and slicer, or printing service, for the adapter and three board trays on [Portable parts to 3D print](Portable-parts-to-3D-print).
- OpenSCAD if adjusting the adapter fit; the source includes printable fit tests.
- A computer and data-capable micro-USB cable for the ESP32.
- For measurement: the pipette, compatible tips, sample and receiving vessels, and a waste container. Follow the [forward](Protocol-Forward-Pipette) or [reverse](Protocol-Reverse-Pipette) protocol.
- For volume calibration: a suitable balance and the manufacturer's calibration procedure. See [Calibration and measurement](Calibration-and-measurement).

## Custom PCB

- KiCad 10 to inspect or edit the native files on [PCB Design](PCB-Design). The prepared [JLCPCB order package](BOM#v105-assembly-package) contains fabrication and assembly files.
- A multimeter and a current-limited 12 V bench supply for initial unloaded checks.
- A soldering iron and solder for separately fitted parts. The v1.05 assembly package includes five through-hole connectors but excludes the two pumps.
- A computer and data-capable micro-USB cable for the external ESP32 controller. Check [firmware compatibility](Firmware#firmware-compatibility) for the board revision.

## Print-file locations

- [DIY panel](Parts-to-3D-print): plates, actuator holders, and board trays.
- [Sensing Setup](Sensing-Setup): GL45 cap, sensing tube, and hose connector.
- [Portable parts](Portable-parts-to-3D-print): inline pipette adapter and board trays.
