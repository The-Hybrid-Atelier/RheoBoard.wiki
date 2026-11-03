Choose your hardware on [Build options](Build-options). The DIY panel, original v1 PCB, current v1.05 PCB, and portable pipette do not all use the same firmware or controls.

## Do I need soldering, CAD, or a custom PCB?

The DIY panel does not require a custom PCB or CAD editing. Solder only if board headers or actuator leads are not fitted. Use a slicer or printing service for the supplied STL files. See [Assembly tools](Assembly-tools).

## Where are the parts and design files?

- **DIY:** [Parts to buy](Parts-to-buy), [Parts to 3D print](Parts-to-3D-print), and [Assembly instructions](Assembly-instructions).
- **PCB:** [BOM](BOM) and [PCB Design](PCB-Design). The current revision is v1.05, within repository version 1.
- **Portable:** [Portable parts to buy](Portable-parts-to-buy) and [Portable parts to 3D print](Portable-parts-to-3D-print).

## Which firmware should I upload?

Use [Firmware compatibility](Firmware#firmware-compatibility). `RheoBoardOTS` defaults to the DIY panel. `RheoBoardPCB` targets the original v1 PCB. Neither is the v1.05 or RheoPipette program.

## What has to be checked before applying power?

For the DIY panel, follow [Steps 02–04](Assembly-instructions#connect-control-boards) and [Step 05](Assembly-instructions#connect-tubing) with power disconnected. Upload and check startup using USB only, then follow [Step 07](Assembly-instructions#first-power-on). Read [Safety](Safety) for adapter fit, power connections, and PCB-specific checks.

## Why does Serial Monitor show a sample count but no REP pressure values?

The DIY REP log reports phase markers and the stored sample count. Pressure samples go over BLE as `/rheo/sense/air`; the REP does not print `#S` samples over USB. See [First REP test](Firmware#first-rep-test) and [Software](Software).

## Does a successful REP test mean the sensor is calibrated?

No. It checks controller completion and a stored sample count. See [Calibration and measurement](Calibration-and-measurement) for pressure and pipette-volume checks.

## Which pipetting protocol should I use?

Use [forward pipetting](Protocol-Forward-Pipette) for water-like aqueous liquids, or [reverse pipetting](Protocol-Reverse-Pipette) for viscous or foaming liquids. Follow the selected page's preparation and recording steps.

## How do I stop?

- **DIY pumps:** remove the 12 V supply. Double-clicking the Qwiic button latches vacuum; a second double-click releases it. Closing the app is not an independent power stop.
- **PCB loads:** remove the 12 V supply. Button behavior depends on the board and firmware; software controls do not interrupt the supply.
- **RheoPipette recording:** press the Qwiic button. In reverse pipetting, keep holding the first stop until recording ends, then discard the excess.

See [Safety](Safety) for the full power-off instructions.

## Can I use the pipette's tip ejector with the printed adapter?

No. Support the adapter and remove the disposable tip manually, then discard it appropriately. The ejector can push the adapter off.
