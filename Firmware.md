# Firmware

License: CC BY-SA 4.0 — see [`LICENSE`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/LICENSE).

The ESP32 sketch is [`2P1V_Adafruit.ino`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/code/firmware/2P1V_Adafruit/2P1V_Adafruit.ino) in [`code/firmware/`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/code/firmware). RheoData notes are in [`code/software/`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/code/software). That firmware and those notes apply to the DIY build, the PCB, and the portable version. Each of those paths writes the install steps on its own firmware step.

From that README: the entry point is `2P1V_Adafruit/2P1V_Adafruit.ino`, this design's 2 pumps, 1
valve bench firmware for RheoData (SparkFun ESP32 Thing Plus, micro-USB, WRL-15663 + 2× L298N +
Qwiic MicroPressure + Qwiic Button + Adafruit ATtiny1616 seesaw breakout). The sketch file and
BLE device name in code are `2P1V_Adafruit`. USB uploads the sketch. After upload, USB may be
disconnected. Portable power is a SparkFun Lithium Ion Battery 1500 mAh, IEC62133 certified (PRT-26059): nominal 3.7 V, and it plugs into the board's JST battery connector (schematic V_BATT, 4.2 V maximum).

<img src="img/esp32-thing-plus/esp32-thing-plus.jpg" width="384" alt="ESP32 Thing Plus">
<img src="img/l298n/l298n.jpg" width="198" alt="L298N">
<img src="img/qwiic-micropressure/qwiic-micropressure.jpg" width="384" alt="Qwiic MicroPressure">
<img src="img/qwiic-button/qwiic-button.jpg" width="384" alt="Qwiic Button">
<img src="img/attiny1616-seesaw/attiny1616-seesaw.jpg" width="384" alt="Adafruit ATtiny1616 Breakout with seesaw">
<img src="img/battery-prt-26059/battery-prt-26059.jpg" width="384" alt="SparkFun Lithium Ion Battery PRT-26059">
