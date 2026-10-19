<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/portable/rheoboard-pipette.jpg" width="480" alt="Current RheoBoardPipette: a Socorex pipette with the inline adapter, Qwiic boards, and a disposable tip">

This is the current RheoBoardPipette. A Socorex pipette carries the inline adapter, the Qwiic boards, and a disposable tip.

The CAD is in [`RheoBoardPipette_CAD`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/BuildYourOwn/RheoBoardPipette/RheoBoardPipette_CAD). The trays are for the ESP32 Thing Plus, the SparkFun Qwiic Button, and the SparkFun Qwiic MicroPressure. The button and the MicroPressure use the same tray file, because the boards are the same size. Print files and these pictures are on [Portable parts to 3D print](Portable-parts-to-3D-print).

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/cad/ots/ESP32_ThingPlus_tray_with_module.png" width="720" alt="ESP32 Thing Plus seated in its tray">

ESP32 Thing Plus tray.

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/cad/ots/MicroPressure_tray_with_module.png" width="720" alt="Qwiic MicroPressure seated in the tray also used for the Qwiic Button">

Qwiic MicroPressure tray. The Qwiic Button uses this same tray.

The same firmware and RheoData notes apply. USB uploads firmware to the SparkFun ESP32 Thing Plus. After upload, USB may be disconnected. Portable power is a [SparkFun Lithium Ion Battery 1500 mAh, IEC62133 certified (PRT-26059)](https://www.sparkfun.com/lithium-ion-battery-1500mah-iec62133-certified.html): nominal 3.7 V, and it plugs into that board's JST battery connector (schematic V_BATT, 4.2 V maximum).

**Next:** [Portable parts to buy](Portable-parts-to-buy).
