The shared sketch is in [`code/firmware/`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/code/firmware). The entry point is [`code/firmware/2P1V_Adafruit/2P1V_Adafruit.ino`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/code/firmware/2P1V_Adafruit/2P1V_Adafruit.ino). RheoData notes are in [`code/software/`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/code/software). This page applies to RheoBoardOTS - DIY, RheoBoard_v1 - PCB, and RheoBoardPipette - Portable. The v1.05 board's PCA9685 and J19 button interface is not verified with this sketch. Pin map, OSC addresses, serial commands, and REP timing are in [`code/firmware/README.md`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/code/firmware/README.md).

The sketch is this design's 2 pumps, 1 valve bench firmware for RheoData (SparkFun ESP32 Thing Plus, micro-USB, WRL-15663 + 2× L298N + Qwiic MicroPressure + Qwiic Button + Adafruit ATtiny1616 seesaw breakout). RheoData is the app used with that firmware. BLE: the device advertises as `2P1V_Adafruit`; control via RheoData bridge / OSC (`rheo/rep`, etc.). Connect RheoData to `2P1V_Adafruit` after the [power-on checks](Assembly-instructions#step-04-power-on-test).

USB uploads the sketch to the SparkFun ESP32 Thing Plus. After upload, USB may be disconnected.

Everyday wall power for RheoBoardOTS - DIY and RheoBoard_v1 - PCB is a 12 V plug. Pump and valve current does not go through the ESP32 5 V pin.

Portable power for the ESP32 is the [SparkFun Lithium Ion Battery 1500 mAh, IEC62133 certified (PRT-26059)](https://www.sparkfun.com/lithium-ion-battery-1500mah-iec62133-certified.html): nominal 3.7 V, plugged into the ESP32 Thing Plus JST battery connector (schematic V_BATT, 4.2 V maximum). The battery powers the ESP32 only.

**You need:** a data-capable micro-USB cable, a computer, Arduino IDE 2.x, and git.

1. In Arduino IDE, install the `esp32` boards package by Espressif Systems. Additional Boards Manager URL: `https://espressif.github.io/arduino-esp32/package_esp32_index.json`.
2. Install these libraries from Library Manager: SparkFun Qwiic Button, SparkFun MicroPressure, Adafruit seesaw Library, and OSC by Adrian Freed. ESP32 BLE Arduino is usually bundled with the `esp32` core. ThingPlusBLEOSC is not on Library Manager.
3. Install ThingPlusBLEOSC by hand:

```bash
cd ~/Documents/Arduino/libraries
git clone https://github.com/cearto/ThingPlusBLEOSC.git
```

Restart Arduino IDE after the clone.

4. Open `2P1V_Adafruit.ino` from `code/firmware/2P1V_Adafruit/`. Select board **SparkFun ESP32 Thing Plus** and the micro-USB port. A plain ESP32-WROOM-32D/E (not S2/S3) can use **ESP32 Dev Module**. Some core versions document `https://dl.espressif.com/dl/package_esp32_index.json` instead of the Boards Manager URL above.
5. Upload. Open Serial Monitor at 115200 and confirm `2P1V_Adafruit initialized`.
6. After upload, USB may be disconnected. On RheoBoardPipette - Portable, plug the PRT-26059 battery into the ESP32 JST connector.

**You should now see:** `2P1V_Adafruit initialized` in Serial Monitor at 115200.
