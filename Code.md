The shared sketch is [`2P1V_Adafruit.ino`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/code/firmware/2P1V_Adafruit/2P1V_Adafruit.ino) in [`code/firmware/2P1V_Adafruit/`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/code/firmware/2P1V_Adafruit). Use Arduino IDE 2.x and the board **SparkFun ESP32 Thing Plus**. This page applies to RheoBoardOTS - DIY, RheoBoard_v1 - PCB, and RheoBoardPipette - Portable. The v1.05 board's PCA9685 and J19 button interface is not verified with this sketch. Pin map, OSC addresses, serial commands, and REP timing are in [`code/firmware/README.md`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/code/firmware/README.md). RheoData notes are in [`code/software/`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/code/software).

Libraries:

- SparkFun Qwiic Button, from Library Manager
- SparkFun MicroPressure, from Library Manager
- Adafruit seesaw Library, from Library Manager
- OSC by Adrian Freed, from Library Manager
- ThingPlusBLEOSC, not on Library Manager. Clone it into the Arduino libraries folder:

```bash
cd ~/Documents/Arduino/libraries
git clone https://github.com/cearto/ThingPlusBLEOSC.git
```

Restart Arduino IDE after the clone.

The `esp32` boards package is from Espressif. Additional Boards Manager URL: `https://espressif.github.io/arduino-esp32/package_esp32_index.json`.

Open `2P1V_Adafruit.ino`. Select **SparkFun ESP32 Thing Plus** and the micro-USB port. Upload. Serial Monitor at 115200 should show `2P1V_Adafruit initialized`. After upload, USB may be disconnected.

The REP command is on [Firmware](Firmware).
