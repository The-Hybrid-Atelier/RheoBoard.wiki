Buy these parts for the DIY panel. Photos are so a builder can recognize the part. Vendor photos stay under their owners' terms. Sources are in [`README.md`](https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/README.md).

## Electronics

| Photo | Part | Qty | Source | Datasheet | Notes |
|---|---|---|---|---|---|
| <img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/esp32-thing-plus/esp32-thing-plus.jpg" width="384" alt="ESP32 Thing Plus"> | SparkFun ESP32 Thing Plus (micro-USB, WRL-15663) | 1 | [SparkFun](https://www.sparkfun.com/sparkfun-esp32-thing-plus.html) | [Schematic](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/hardware/references/datasheets/ESP32_Thing_Plus_Schematic.pdf), [graphical datasheet](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/hardware/references/datasheets/ESP32_Thing_Plus_Graphical_Datasheet.pdf) | MCU; plain ESP32-WROOM-32D/E (not S2/S3); USB uploads firmware and powers the ESP32 on this DIY route. The 12 V adapter does not power the ESP32. These steps do not connect a battery. Qwiic port for the sensor chain |
| <img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/attiny1616-seesaw/attiny1616-seesaw.jpg" width="384" alt="Adafruit ATtiny1616 Breakout with seesaw"> | Adafruit ATtiny1616 Breakout with seesaw, STEMMA QT/Qwiic (PID 5690) | 1 | [Adafruit](https://www.adafruit.com/product/5690) | [Adafruit seesaw guide](https://learn.adafruit.com/adafruit-attiny817-seesaw) | I2C `0x49`; 3.3 V Qwiic logic; PWM/GPIO output |
| <img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/l298n/l298n.jpg" width="198" alt="L298N"> | L298N dual H-bridge module | 2 | [Search](https://www.amazon.com/s?k=L298N+motor+driver) | [ST L298](https://www.st.com/resource/en/datasheet/l298.pdf) | #1 drives two pumps; #2 drives one valve. The photo is a generic-module stand-in. |
| <img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/qwiic-button/qwiic-button.jpg" width="384" alt="Qwiic Button"> | SparkFun Qwiic Button, red (BOB-15932) | 1 | [SparkFun](https://www.sparkfun.com/sparkfun-qwiic-button.html) | [Schematic](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/hardware/references/datasheets/Qwiic_Button_Schematic.pdf) | I2C `0x6F`; Qwiic |
| <img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/qwiic-cable/qwiic-cable.jpg" width="384" alt="SparkFun Flexible Qwiic Cable, 50 mm"> | Qwiic cables | 3 | [SparkFun Flexible Qwiic Cable, 50 mm (PRT-17260)](https://www.sparkfun.com/flexible-qwiic-cable-50mm.html) | — | Four Qwiic boards daisy-chained on one I2C bus. The photo is that cable. |
| <img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/micro-usb-cable/micro-usb-cable.jpg" width="384" alt="SparkFun USB Micro-B cable, 6 foot"> | micro-USB cable | 1 | [SparkFun USB Micro-B Cable, 6 foot (CAB-10215)](https://www.sparkfun.com/usb-micro-b-cable-6-foot.html) | — | Flash `2P1V_Adafruit.ino`; also powers the ESP32 during upload and bench use. The photo is that cable. |
| <img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/power-adapter-alt-1202/power-adapter-alt-1202.jpg" width="384" alt="Cysljoyful AC/DC adapter, model ALT-1202"> | Cysljoyful AC/DC adapter, model ALT-1202 | 1 | [Amazon](https://www.amazon.com/Supply-Universal-Adapter-100-240-Transformer/dp/B0D269PYK9) | — | The power cable is one Cysljoyful AC/DC adapter, model ALT-1202, output 12 V DC 2 A, input 100–240 V AC 50–60 Hz, with a center-positive barrel plug 5.5 mm outside and 2.5 mm inside (https://www.amazon.com/Supply-Universal-Adapter-100-240-Transformer/dp/B0D269PYK9): the everyday 12 V wall adapter that feeds the pump and valve supplies (DIY via the L298N motor-power inputs, PCB via the board 12 V input), sharing ground with the ESP32. Pump and valve current does not go through the ESP32 5 V pin. |

## Sensing

| Photo | Part | Qty | Source | Datasheet | Notes |
|---|---|---|---|---|---|
| <img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/qwiic-micropressure/qwiic-micropressure.jpg" width="384" alt="Qwiic MicroPressure"> | SparkFun Qwiic MicroPressure (MPRLS) | 1 | [SparkFun](https://www.sparkfun.com/sparkfun-qwiic-micropressure-sensor.html) | [Honeywell MPR series](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/hardware/references/datasheets/Honeywell_MPR_Series_Datasheet.pdf) | I2C `0x18`; Qwiic |
| <img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/air-pump-4699/air-pump-4699.jpg" width="384" alt="Adafruit 4699 air pump"> | Air pump / vacuum motor (Adafruit 4699, ZR370-02PM) | 2 | [Adafruit](https://www.adafruit.com/product/4699) | [ZR370-02PM](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/hardware/references/datasheets/ZR370-02PM_4.5V.pdf) | ~4.5 V / ~500 mA each; 2.5 LPM; 58.2 × Ø27.0 mm nominal |
| <img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/air-valve-4663/air-valve-4663.jpg" width="384" alt="Adafruit 4663 air valve"> | 6 V air valve (Adafruit 4663, FA0520E) | 1 | [Adafruit](https://www.adafruit.com/product/4663) | [FA0520E](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/hardware/references/datasheets/4663_C14660_DC_6V.pdf) | 3-port flip selector |
| <img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/silicone-tube-4661/silicone-tube-4661.jpg" width="384" alt="Adafruit 4661 silicone tubing"> | Silicone tubing, Adafruit 4661 | 1 | [Adafruit](https://www.adafruit.com/product/4661) | — | 1 m, 3 mm ID, 5 mm OD, for air only. |
| <img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/gl45-bottle/gl45-bottle.jpg" width="240" alt="Example GL45 lab reagent bottle: a clear DURAN 250 mL bottle with a GL45 screw cap."> | GL45 lab reagent bottle | — | [Example photo](https://commons.wikimedia.org/wiki/File:DURAN%C2%AE_laboratory_bottle_250ml.jpg) | — | Recommended sample container. The photo is one example, a DURAN 250 mL bottle with a GL45 cap, by Lucasbosch, [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/). A beaker, cup, or any other fluid container is also fine. Between samples, rinse the tube with water. |

## Also required for this assembly

| Part | Qty | Notes |
|---|---|---|
| Tee | 1 | Joins the valve common, the sensor branch, and the sensing-tube branch. Model pending. |
| Hookup wire | pending | Type and gauge pending. |
| Zip ties | pending | Fastener for the pump holders, the valve bracket, and the boards on the base panel. The base panel has 4 mm holes. Product and count pending. |

## Optional

Optional for the DIY assembly steps. The portable build lists the battery on [Portable parts to buy](Portable-parts-to-buy).

| Photo | Part | Qty | Source | Datasheet | Notes |
|---|---|---|---|---|---|
| <img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/battery-prt-26059/battery-prt-26059.jpg" width="384" alt="SparkFun Lithium Ion Battery PRT-26059"> | SparkFun Lithium Ion Battery 1500 mAh, IEC62133 certified (PRT-26059) | optional | [SparkFun](https://www.sparkfun.com/lithium-ion-battery-1500mah-iec62133-certified.html) | [ESP32 schematic](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/hardware/references/datasheets/ESP32_Thing_Plus_Schematic.pdf) | Optional for these DIY steps. Leave it disconnected. Nominal 3.7 V, 1500 mAh, terminated with a 2-pin JST-PH connector (2 mm pin spacing), with built-in protection. It plugs into the ESP32 Thing Plus JST battery connector (schematic V_BATT, 4.2 V maximum). |
| <img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/ftllb220-6005/ftllb220-6005.jpg" width="384" alt="Value Plastics FTLLB220-6005 female luer panel-mount fitting"> | Value Plastics FTLLB220-6005 female luer-thread panel-mount fitting | optional | [Nordson MEDICAL](https://fluid-components.nordsonmedical.com/shop/fluid-components/Luer%20Fitting/FTLLB220-6005) | — | Optional luer fitting for the sensing tube. The assembly steps do not require it. The photo is the manufacturer's drawing of that fitting. |

Before substituting a part, confirm its electrical, pneumatic, mechanical, and firmware compatibility against the notes in `BuildYourOwn/hardware/`, `BuildYourOwn/cad/`, and `code/firmware/README.md`.

**Next:** [Parts to 3D print](Parts-to-3D-print).
