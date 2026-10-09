# Firmware

License: CC BY-SA 4.0 — see [`LICENSE`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/LICENSE).

The ESP32 sketch is [`2P1V_Adafruit.ino`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/code/firmware/2P1V_Adafruit/2P1V_Adafruit.ino).
Install steps are in the [Toolchain section](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/code/firmware/README.md#toolchain) of the
firmware reference, [`code/firmware/README.md`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/code/firmware/README.md). That firmware, and the RheoData
notes in [`code/software/README.md`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/code/software/README.md), apply to the DIY build, the PCB, and the
portable version.

From that README: the entry point is `2P1V_Adafruit/2P1V_Adafruit.ino`, this design's 2 pumps, 1
valve bench firmware for RheoData (SparkFun ESP32 Thing Plus, micro-USB, WRL-15663 + 2× L298N +
Qwiic MicroPressure + Qwiic Button + Adafruit ATtiny1616 seesaw breakout). The sketch file and
BLE device name in code are `2P1V_Adafruit`. USB uploads the sketch. After upload, USB may be
disconnected. Portable power is a SparkFun Lithium Ion Battery 1500 mAh, IEC62133 certified (PRT-26059): nominal 3.7 V, and it plugs into the board's JST battery connector (schematic V_BATT, 4.2 V maximum).

<img src="img/esp32-thing-plus/esp32-thing-plus.jpg" width="480" alt="ESP32 Thing Plus">
<img src="img/l298n/l298n.jpg" width="248" alt="L298N">
<img src="img/qwiic-micropressure/qwiic-micropressure.jpg" width="480" alt="Qwiic MicroPressure">
<img src="img/qwiic-button/qwiic-button.jpg" width="480" alt="Qwiic Button">
<img src="img/attiny1616-seesaw/attiny1616-seesaw.jpg" width="480" alt="Adafruit ATtiny1616 Breakout with seesaw">
<img src="img/battery-prt-26059/battery-prt-26059.jpg" width="480" alt="SparkFun Lithium Ion Battery PRT-26059">
