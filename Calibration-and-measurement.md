## Choose a measurement procedure

- **DIY:** complete [assembly and the first REP test](Assembly-instructions#run-one-rep-and-finish), then use the [Sensing Setup](Sensing-Setup) and [RheoData notes](Software).
- **RheoPipette:** use [forward pipetting](Protocol-Forward-Pipette) for water-like liquids or [reverse pipetting](Protocol-Reverse-Pipette) for viscous or foaming liquids.
- **PCB:** check [firmware compatibility](Firmware#firmware-compatibility). The original-v1 `RheoBoardPCB` firmware provides `PRESSURE` without running a pump.

## Calibration checks

- **Pressure:** compare the absolute-pressure reading with an independent reference. An open sensor reads atmospheric pressure, not zero; subtracting a baseline does not calibrate it.
- **Pipette volume:** check the pipette and tip first, then the complete adapter-and-sensor assembly. Use repeated gravimetric measurements across the working range; assess bias and repeatability. Follow the adapter calibration notes and Socorex instructions listed in References.
- **REP:** a completed log checks controller completion and sample count. Changing [pump settings](Firmware#defaults) does not calibrate pressure or volume.

[Safety](Safety)

[References](Citation-and-Acknowledgements#support-page-references)
