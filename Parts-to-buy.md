# Parts to buy

License: CC BY-SA 4.0 — see [`LICENSE`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/LICENSE).

Buy these parts for the DIY panel. Photos are so a builder can recognize the part. Vendor photos stay under their owners' terms. Sources are in [`img/README.md`](img/README.md). A TODO row names a part the build uses whose exact type, size, or quantity is not documented yet.

| Photo | Part | Qty | Source | Datasheet | Notes |
|---|---|---|---|---|---|
| <img src="img/esp32-thing-plus/esp32-thing-plus.jpg" width="384" alt="ESP32 Thing Plus"> | SparkFun ESP32 Thing Plus (micro-USB, WRL-15663) | 1 | [SparkFun](https://www.sparkfun.com/sparkfun-esp32-thing-plus.html) | [Schematic](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/hardware/references/datasheets/ESP32_Thing_Plus_Schematic.pdf), [graphical datasheet](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/hardware/references/datasheets/ESP32_Thing_Plus_Graphical_Datasheet.pdf) | MCU; plain ESP32-WROOM-32D/E (not S2/S3); USB uploads firmware; after upload, USB may be disconnected; Qwiic port for sensor chain |
| <img src="img/qwiic-micropressure/qwiic-micropressure.jpg" width="384" alt="Qwiic MicroPressure"> | SparkFun Qwiic MicroPressure (MPRLS) | 1 | [SparkFun](https://www.sparkfun.com/sparkfun-qwiic-micropressure-sensor.html) | [Honeywell MPR series](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/hardware/references/datasheets/Honeywell_MPR_Series_Datasheet.pdf) | I2C `0x18`; Qwiic |
| <img src="img/qwiic-button/qwiic-button.jpg" width="384" alt="Qwiic Button"> | SparkFun Qwiic Button, red (BOB-15932) | 1 | [SparkFun](https://www.sparkfun.com/sparkfun-qwiic-button.html) | [Schematic](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/hardware/references/datasheets/Qwiic_Button_Schematic.pdf) | I2C `0x6F`; Qwiic |
| <img src="img/attiny1616-seesaw/attiny1616-seesaw.jpg" width="384" alt="Adafruit ATtiny1616 Breakout with seesaw"> | Adafruit ATtiny1616 Breakout with seesaw, STEMMA QT/Qwiic (PID 5690) | 1 | [Adafruit](https://www.adafruit.com/product/5690) | [Adafruit seesaw guide](https://learn.adafruit.com/adafruit-attiny817-seesaw) | I2C `0x49`; 3.3 V Qwiic logic; PWM/GPIO output |
| <img src="img/l298n/l298n.jpg" width="198" alt="L298N"> | L298N dual H-bridge module | 2 | [Search](https://www.amazon.com/s?k=L298N+motor+driver) | [ST L298](https://www.st.com/resource/en/datasheet/l298.pdf) | #1 drives two pumps; #2 drives one valve. The photo is a generic-module stand-in. |
| <img src="img/air-pump-4699/air-pump-4699.jpg" width="384" alt="Adafruit 4699 air pump"> | Air pump / vacuum motor (Adafruit 4699, ZR370-02PM) | 2 | [Adafruit](https://www.adafruit.com/product/4699) | [ZR370-02PM](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/hardware/references/datasheets/ZR370-02PM_4.5V.pdf) | ~4.5 V / ~500 mA each; 2.5 LPM; 58.2 × Ø27.0 mm nominal |
| <img src="img/air-valve-4663/air-valve-4663.jpg" width="384" alt="Adafruit 4663 air valve"> | 6 V air valve (Adafruit 4663, FA0520E) | 1 | [Adafruit](https://www.adafruit.com/product/4663) | [FA0520E](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/hardware/references/datasheets/4663_C14660_DC_6V.pdf) | 3-port flip selector |
| — | DC power adapter 12 V | 1 | — | — | Everyday wall power for this DIY build and for the PCB. On this build, external supply for both L298N motor rails; ≥ 2 A recommended; share GND with ESP32. Pump and valve current does not go through the ESP32 5 V pin. |
| <img src="img/battery-prt-26059/battery-prt-26059.jpg" width="384" alt="SparkFun Lithium Ion Battery PRT-26059"> | SparkFun Lithium Ion Battery 1500 mAh, IEC62133 certified (PRT-26059) | 1 | [SparkFun](https://www.sparkfun.com/lithium-ion-battery-1500mah-iec62133-certified.html) | [ESP32 schematic](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/hardware/references/datasheets/ESP32_Thing_Plus_Schematic.pdf) | Nominal 3.7 V, 1500 mAh, terminated with a 2-pin JST-PH connector (2 mm pin spacing), with built-in protection. It plugs into the ESP32 Thing Plus JST battery connector (schematic V_BATT, 4.2 V maximum). |
| <img src="img/silicone-tube-4661/silicone-tube-4661.jpg" width="384" alt="Adafruit 4661 silicone tubing"> | Silicone tubing, Adafruit 4661 | 1 | [Adafruit](https://www.adafruit.com/product/4661) | — | 1 m, 3 mm ID, 5 mm OD, for air only. TODO: length of each run. |
| — | Qwiic cables | 3 | [SparkFun cables](https://www.sparkfun.com/cables.html) | — | Four Qwiic boards daisy-chained on one I2C bus |
| — | micro-USB cable | 1 | — | — | Flash `2P1V_Adafruit.ino`; also powers the ESP32 during upload and bench use |
| — | Value Plastics FTLLB220-6005 female luer-thread panel-mount fitting | 1 | — | — | The sensing tube's luer is intended to mate with it. TODO: where to buy it. |
| — | Tee | TODO | — | — | TODO: the part that tees the pressure sensor into the shared line. |
| — | Hookup wire | TODO | — | — | TODO: type and gauge. Discrete point-to-point wires carry the seesaw-to-L298N signals. |
| — | 4 mm zip ties | TODO | — | — | Fasteners for the panel. A count is not stated. |

Sample container: a GL45 lab reagent bottle is recommended. A beaker, cup, or any other fluid container is also fine. Between samples, rinse the tube with water.

Pumps are rated about 4.5–5 V and the valve about 6 V. Adafruit's about 50% pump duty-cycle recommendation describes intermittent run time, not a 50% PWM ceiling. Firmware may use brief higher-PWM pulses. The pumps should not run continuously.

**Next:** [Parts to 3D print](Parts-to-3D-print).
