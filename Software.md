RheoData software notes are in [`software`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/code/software).

The installation guide covers the RheoBoardOTS DIY sketch. For the current v2 PCB and earlier boards, see [firmware compatibility](Firmware#firmware-compatibility).

RheoPipette measurement steps are on [Forward pipetting](Protocol-Forward-Pipette) and [Reverse pipetting](Protocol-Reverse-Pipette). They start pressure recording in RheoData and finish it with the Qwiic button.

For the original v1 PCB, use the dedicated [RheoBoardPCB firmware](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/code/RheoBoardPCB). It advertises as `RheoBoardPCB`; software that filters for `RheoBoardOTS` must accept that device name. See [Firmware compatibility](Firmware#firmware-compatibility).

The [First REP test](Firmware#first-rep-test) checks the REP log in USB Serial Monitor. Pressure values are sent over BLE and are not displayed in that log.
