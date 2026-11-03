## Choose a measurement procedure

- **DIY:** complete [assembly and the first REP test](Assembly-instructions#run-one-rep-and-finish), then use the [Sensing Setup](Sensing-Setup) and [RheoData notes](Software).
- **RheoPipette:** use [forward pipetting](Protocol-Forward-Pipette) for water-like liquids or [reverse pipetting](Protocol-Reverse-Pipette) for viscous or foaming liquids.
- **PCB:** check [firmware compatibility](Firmware#firmware-compatibility). The original-v1 [RheoBoardPCB firmware](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/code/RheoBoardPCB#controls) provides `PRESSURE` without running a pump.

## Calibration checks

- **Pressure:** compare the absolute-pressure reading with an independent reference. An open sensor reads atmospheric pressure, not zero; subtracting a baseline does not calibrate it.
- **Pipette volume:** check the pipette and tip first, then the complete adapter-and-sensor assembly. Use repeated gravimetric measurements across the working range; assess bias and repeatability. Follow the [adapter calibration notes](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/RheoPipette/RheoPipette_CAD/inline_pipette_sensor_prototype.scad) and [Socorex instructions](Citation-and-Acknowledgements#rheopipette-protocol-references).
- **REP:** a completed log checks controller completion and sample count. Changing [pump settings](Firmware#defaults) does not calibrate pressure or volume.

[Safety](Safety) · [MicroPressure sensor reference](https://www.sparkfun.com/sparkfun-qwiic-micropressure-sensor.html)
