Choose the measurement procedure for your build. Read [Safety](Safety) before connecting power or handling a sample.

## RheoBoardOTS - DIY

- Complete the [assembly instructions](Assembly-instructions), including the [First REP test](Firmware#first-rep-test).
- That test checks the controller's REP log and stored sample count. USB Serial Monitor does not display the REP pressure samples; they are sent over BLE as `/rheo/sense/air`, in pascals.
- Use the [Sensing Setup](Sensing-Setup) for the GL45 bottle, printed cap, and sensing tube. Connect the air line as shown in [Assembly Step 05](Assembly-instructions#connect-tubing), keeping liquid out of the sensor branch.
- See [Software](Software) for RheoData and [Firmware defaults](Firmware#defaults) for the pump timing and drive settings.

## RheoPipette - Portable

| Sample | Procedure |
|---|---|
| Water, dilute saline, and dilute buffers | [Forward pipetting](Protocol-Forward-Pipette) |
| Glycerol solutions, oils, and foaming solutions | [Reverse pipetting](Protocol-Reverse-Pipette) |

Follow the selected protocol from preparation through tip removal. Start pressure recording in RheoData with the tip outside the liquid and the plunger at rest. Press the Qwiic button to stop recording. For reverse pipetting, hold the first stop until recording ends, then discard the excess into waste.

Keep liquid in the disposable tip and the sensor connection dry. Support the adapter and remove the tip manually; do not use the pipette's tip-ejector button.

## Calibration

A completed REP log or a recorded pressure trace is not a calibration.

- **Pressure:** the MPRLS measures absolute pressure. An open sensor reads ambient atmospheric pressure, not zero. Compare it with an independent absolute-pressure reference under the same conditions. A baseline subtraction expresses change from the baseline; it does not establish sensor accuracy across the measurement range.
- **Pipette volume:** check the unmodified pipette and tip first, then the complete adapter-and-sensor assembly using repeated gravimetric measurements across the working volume range. Assess both bias and repeatability. Follow the pipette manufacturer's calibration procedure; the printed adapter adds air volume and its CAD dimensions do not establish dispensing accuracy.
- **REP settings:** pump power, phase times, and sample spacing are controller settings. Changing them does not calibrate pressure or pipette volume. DIY settings are held in RAM and reset on power loss.

## PCB measurements

Use the firmware for the exact board revision. The dedicated [RheoBoardPCB firmware](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/code/RheoBoardPCB) targets the original v1 PCB and provides a `PRESSURE` command for an absolute-pressure reading without running a pump. It does not support v1.05. See [Firmware compatibility](Firmware#firmware-compatibility) before connecting a controller.

## References

- [SparkFun Qwiic MicroPressure](https://www.sparkfun.com/sparkfun-qwiic-micropressure-sensor.html): absolute-pressure sensor and datasheet.
- [Inline-adapter source and calibration notes](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/RheoPipette/RheoPipette_CAD/inline_pipette_sensor_prototype.scad).
- [Socorex Acura operating instructions](https://www.socorex.com/images/Documents/LAB/Operating%20Instructions/Acura%20manual/Acura_manual_815_825_835_855_Operating_Instructions_EN_DE_FR.pdf).
