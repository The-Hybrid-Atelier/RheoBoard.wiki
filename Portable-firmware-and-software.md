# Portable firmware and software

License: CC BY-SA 4.0 — see [`LICENSE`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/LICENSE).

The firmware for this path is the shared sketch in [`code/firmware/`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/code/firmware). The entry point is [`code/firmware/2P1V_Adafruit/2P1V_Adafruit.ino`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/code/firmware/2P1V_Adafruit/2P1V_Adafruit.ino). RheoData notes are in [`code/software/`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/code/software). Those two folders are shared by the DIY build, the PCB, and the portable version.

USB uploads firmware to the SparkFun ESP32 Thing Plus. After upload, USB may be disconnected. Portable power is the SparkFun Lithium Ion Battery 1500 mAh, IEC62133 certified (PRT-26059): nominal 3.7 V, plugged into the ESP32 Thing Plus JST battery connector (schematic V_BATT, 4.2 V maximum). The battery powers the ESP32 only.

**You need:** a data-capable micro-USB cable, a computer, Arduino IDE 2.x, and git.

1. In Arduino IDE, install the `esp32` boards package by Espressif Systems. Additional Boards Manager URL: `https://espressif.github.io/arduino-esp32/package_esp32_index.json`.
2. Install these libraries from Library Manager: SparkFun Qwiic Button, SparkFun MicroPressure, Adafruit seesaw Library, and OSC by Adrian Freed.
3. Install ThingPlusBLEOSC by hand:

```bash
cd ~/Documents/Arduino/libraries
git clone https://github.com/cearto/ThingPlusBLEOSC.git
```

Restart Arduino IDE after the clone.

4. Open `2P1V_Adafruit.ino` from `code/firmware/2P1V_Adafruit/`. Select board **SparkFun ESP32 Thing Plus** and the micro-USB port.
5. Upload. Open Serial Monitor at 115200 and confirm `2P1V_Adafruit initialized`.
6. After upload, USB may be disconnected. Plug the PRT-26059 battery into the ESP32 JST connector.

**You should now see:** `2P1V_Adafruit initialized` in Serial Monitor at 115200.

Download, pairing, the connected indicator, and how to start and name a REP are still TODO. They will be specified later in `code/software/` and in `code/firmware/`.
