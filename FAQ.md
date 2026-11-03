## Which build and parts do I need?

Start with [Build options](Build-options), then follow its parts and assembly links.

## Do I need soldering or CAD?

DIY needs soldering only for missing headers or actuator leads. Supplied STL files need a slicer, not CAD editing. See [Assembly tools](Assembly-tools).

## Which firmware should I upload?

Check [Firmware compatibility](Firmware#firmware-compatibility) for your exact board revision.

## What should I check before power-on?

Follow [Safety](Safety) and the DIY [wiring checks](Assembly-instructions#check-wiring-before-power-on), [USB-only startup](Firmware#diy-startup-check), and [first power-on](Assembly-instructions#first-power-on).

## Why are REP pressure values missing from Serial Monitor?

DIY REP samples go over BLE; USB shows phases and sample count. See [First REP test](Firmware#first-rep-test).

## Does a successful REP test mean it is calibrated?

No. See [Calibration and measurement](Calibration-and-measurement).

## Which pipetting method should I use?

[Forward](Protocol-Forward-Pipette) for water-like liquids; [reverse](Protocol-Reverse-Pipette) for viscous or foaming liquids.

## How do I stop?

- **Pumps and valves:** remove 12 V. See [Safety](Safety#power-and-stopping).
- **RheoPipette recording:** press the Qwiic button. In reverse pipetting, hold the first stop until recording ends.

## Can I use the pipette's tip ejector?

No. Support the adapter and remove the tip manually.

[References](Citation-and-Acknowledgements#support-page-references)
