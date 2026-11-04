Purchased parts for **one current RheoBoardOTS DIY panel**: two pumps, one valve, **two L298N driver modules**, and **one PCA9685 breakout board**. Quantities below are for one panel; wire and fastener packs provide spare material.

[Electronics](#electronics) · [Power and cables](#power-and-cables) · [Sensing](#sensing) · [Assembly supplies](#also-required-for-this-assembly) · [Optional](#optional)

Use this list with [Assembly instructions](Assembly-instructions). Also obtain the [printed panel, holders and trays](Parts-to-3D-print), the [sensing cap, tube and hose connector](Sensing-Setup) for the GL45 setup, and the [assembly tools](Assembly-tools).

Photos identify the parts; vendor photos retain their owners’ terms. [Photo sources](https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/README.md); [PCA9685 photo source](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/RheoBoardOTS/images/README.md).

## Electronics

| Photo | Part | Qty | Purchase link | Datasheet | Notes |
|---|---|---|---|---|---|
| <img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/esp32-thing-plus/esp32-thing-plus.jpg" width="180" alt="ESP32 Thing Plus"> | SparkFun ESP32 Thing Plus (micro-USB, WRL-15663) | 1 | [SparkFun](https://www.sparkfun.com/sparkfun-thing-plus-esp32-wroom-micro-b.html) | [Schematic](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/RheoBoardOTS/hardware/references/datasheets/ESP32_Thing_Plus_Schematic.pdf), [graphical datasheet](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/RheoBoardOTS/hardware/references/datasheets/ESP32_Thing_Plus_Graphical_Datasheet.pdf) | Classic ESP32-WROOM-32D/E, micro-USB model. USB powers the ESP32 and Qwiic chain; the 12 V adapter powers the drivers. Use the board selected by the current firmware. |
| <img src="https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/main/BuildYourOwn/RheoBoardOTS/images/adafruit-815-top.jpg" width="180" alt="Adafruit 815 PCA9685 breakout board"> | PCA9685 PWM driver breakout — Adafruit 815 | 1 | [Adafruit](https://www.adafruit.com/product/815) | [PCA9685](https://www.nxp.com/docs/en/data-sheet/PCA9685.pdf) | Buy the complete breakout board. I2C `0x40`; VCC is 3.3 V. Includes loose headers to solder and onboard 220 Ω output resistors. V+ and OE stay open. |
| <img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/l298n/l298n.jpg" width="180" alt="L298N"> | L298N dual H-bridge module | **2** | [Search](https://www.amazon.com/s?k=L298N+motor+driver) | [ST L298](https://www.st.com/resource/en/datasheet/l298.pdf) | Complete modules with heatsink, screw terminals, onboard 5 V regulator and removable 5V-EN/ENA/ENB caps. Left: PUMP1 (vacuum). Right: PUMP2 (pressure) and valve. Compare board dimensions with the 45 × 45 mm tray pocket before buying. |
| <img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/qwiic-button/qwiic-button.jpg" width="180" alt="Qwiic Button"> | SparkFun Qwiic Button, red (BOB-15932) | 1 | [SparkFun](https://www.sparkfun.com/sparkfun-qwiic-button-red-led.html) | [Schematic](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/RheoBoardOTS/hardware/references/datasheets/Qwiic_Button_Schematic.pdf) | I2C `0x6F`; Qwiic |
| <img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/qwiic-micropressure/qwiic-micropressure.jpg" width="180" alt="Qwiic MicroPressure"> | SparkFun Qwiic MicroPressure sensor (MPRLS) | 1 | [SparkFun](https://www.sparkfun.com/sparkfun-qwiic-micropressure-sensor.html) | [Honeywell MPR series](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/RheoBoardOTS/hardware/references/datasheets/Honeywell_MPR_Series_Datasheet.pdf) | I2C `0x18`; Qwiic |

## Power and cables

The panel uses **both USB power and a 12 V wall adapter**. Buy the **female barrel-jack-to-screw-terminal connector separately** from the wall adapter.

| Photo | Part | Qty | Purchase link | Datasheet | Notes |
|---|---|---|---|---|---|
| <img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/power-adapter-alt-1202/power-adapter-alt-1202.jpg" width="180" alt="Cysljoyful AC/DC adapter, model ALT-1202"> | 12 V DC, 2 A wall adapter — Cysljoyful ALT-1202 | 1 | [Amazon](https://www.amazon.com/Supply-Universal-Adapter-100-240-Transformer/dp/B0D269PYK9) | — | Input 100–240 V AC, 50–60 Hz; center-positive barrel plug, listed as 5.5 × 2.5 mm. Feeds both L298N motor-power inputs through the jack and breadboard. Confirm plug/jack fit before purchase and power-on. |
| — | Power cable connector — female DC barrel jack to screw terminals (SparkFun PRT-10288) | 1 | [SparkFun](https://www.sparkfun.com/dc-barrel-jack-adapter-female.html) | — | 5.5 × 2.1 mm female jack; center positive, sleeve negative. The listed ALT-1202 plug has a different inner diameter (2.5 mm). Confirm a secure electrical fit or select a connector matching the supplied plug. Wire the terminals through the breadboard to both drivers. |
| <img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/micro-usb-cable/micro-usb-cable.jpg" width="180" alt="SparkFun USB Micro-B cable, 6 foot"> | Data-capable micro-USB cable | 1 | [SparkFun USB Micro-B Cable, 6 foot (CAB-10215)](https://www.sparkfun.com/usb-micro-b-cable-6-foot.html) | — | Uploads RheoBoardOTS.ino and powers the ESP32 during use. Match the computer end to your USB port, or provide the appropriate USB adapter. |
| <img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/qwiic-cable/qwiic-cable.jpg" width="180" alt="SparkFun Flexible Qwiic Cable, 50 mm"> | Qwiic cables | 2 | [SparkFun Flexible Qwiic Cable, 50 mm (PRT-17260)](https://www.sparkfun.com/flexible-qwiic-cable-50mm.html) | — | Two Qwiic-to-Qwiic cables: ESP32 → Button → MicroPressure. Choose lengths that reach between the mounted boards without tension; the linked 50 mm cable is one length option. |
| — | Qwiic-to-female-jumper cable, 4-pin (SparkFun CAB-17261) | 1 | [SparkFun](https://www.sparkfun.com/flexible-qwiic-cable-female-jumper-4-pin.html) | — | 150 mm; connects the sensor’s spare Qwiic socket to the PCA9685 male header: black GND, red VCC (3.3 V), blue SDA, yellow SCL. |
| — | Solderless breadboard with power buses | 1 | [SparkFun PRT-12002](https://www.sparkfun.com/breadboard-self-adhesive-white.html) | — | Example 400-point board for the documented jack-to-driver distribution. Select contacts and wire suitable for the load current; check available panel space. |

Follow [driver and power wiring](Assembly-instructions#connect-drivers-and-power) and [Safety](Safety). The two L298N +5 V outputs stay separate. The pumps are rated about 4.5 V and the valve about 6 V; the documented panel feeds the drivers from 12 V and requires the specified firmware and power-on checks.

## Sensing

| Photo | Part | Qty | Purchase link | Datasheet | Notes |
|---|---|---|---|---|---|
| <img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/air-pump-4699/air-pump-4699.jpg" width="180" alt="Adafruit 4699 air pump"> | Air pump / vacuum motor (Adafruit 4699, ZR370-02PM) | 2 | [Adafruit](https://www.adafruit.com/product/4699) | [ZR370-02PM](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/RheoBoardOTS/hardware/references/datasheets/ZR370-02PM_4.5V.pdf) | PUMP1 provides vacuum; PUMP2 provides pressure. About 4.5 V / 500 mA each; 2.5 LPM; nominal body 58.2 × Ø27 mm. |
| <img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/air-valve-4663/air-valve-4663.jpg" width="180" alt="Adafruit 4663 air valve"> | 6 V air valve (Adafruit 4663, FA0520E) | 1 | [Adafruit](https://www.adafruit.com/product/4663) | [FA0520E](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/RheoBoardOTS/hardware/references/datasheets/4663_C14660_DC_6V.pdf) | 3-port flip selector |
| <img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/silicone-tube-4661/silicone-tube-4661.jpg" width="180" alt="Adafruit 4661 silicone tubing"> | Silicone tubing, Adafruit 4661 | 1 × 1 m length | [Adafruit](https://www.adafruit.com/product/4661) | — | 3 mm ID, 5 mm OD silicone tubing for the air connections. Cut to the panel layout; obtain extra length if extending the sensing branch. Keep liquid out of the sensor and pumps. |
| — | Barbed tee for 3 mm-ID tubing | 1 | [Purchase search: 3 mm tubing tee](https://www.amazon.com/s?k=3mm+ID+tubing+barbed+tee) | — | Joins the valve common, sensor branch and sensing-tube branch. Select by the tubing inside diameter; check all three barbs fit securely. |
| <img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/gl45-bottle/gl45-bottle.jpg" width="180" alt="Example GL45 lab reagent bottle: a clear DURAN 250 mL bottle with a GL45 screw cap."> | GL45 lab reagent bottle | 1 container | [Purchase search: GL45 laboratory bottle](https://www.amazon.com/s?k=GL45+laboratory+bottle) | — | Use a GL45 bottle with the printed [Sensing Setup](Sensing-Setup), or an existing beaker/cup for another sensing-tube arrangement. Photo: DURAN 250 mL example by Lucasbosch, [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/), [original](https://commons.wikimedia.org/wiki/File:DURAN%C2%AE_laboratory_bottle_250ml.jpg). |

For water-compatible samples, rinse the sample-contact tube between samples while keeping rinse liquid out of the sensor branch and pumps. See [Maintenance](Maintenance).

## Also required for this assembly

Purchase quantities below are supply packs, not a fixed cut list. Cut wires and ties to fit the mounted components.

| Part | Qty to obtain | Purchase link | Use |
|---|---|---|---|
| Female-to-female jumper wires, 2.54 mm pitch | 1 pack; at least 3 leads | [Adafruit 1949, 20 × 300 mm](https://www.adafruit.com/product/1949) | Three signal leads from PCA9685 channels 10, 9 and 8 to the L298N enable pins. Choose lengths that reach. |
| Insulated hookup wire | 1 spool or assortment | [Adafruit 288, 22 AWG solid-core](https://www.adafruit.com/product/288) | Jack-to-breadboard and breadboard-to-driver connections, driver input ties, and actuator leads if not supplied. Size wire for the current and terminal contacts; label positive and negative. |
| Female-to-male jumper wires, 2.54 mm pitch | 1 pack | [Purchase search: female-to-male jumper wires](https://www.amazon.com/s?k=2.54mm+female+to+male+jumper+wires) | Driver input pins to their own 5 V/GND connections; use bare or suitably terminated wire at screw terminals. Follow the assembly wiring table. |
| Narrow nylon zip ties | 1 pack | [Purchase search: 2.5 mm-wide zip ties](https://www.amazon.com/s?k=2.5mm+wide+nylon+zip+ties) | Secure two pumps and one valve in their printed holders; select lengths that wrap around each holder. Tie width must fit the plate’s 4 mm holes. |

The PCA9685’s supplied headers require soldering. Obtain solder and a soldering iron if you do not already have them; see [Assembly tools](Assembly-tools). Check purchased boards and actuators for fitted headers and leads before assembly.

## Optional

These are outside the USB-powered panel shopping list. Leave the battery disconnected for the documented assembly and first test.

| Photo | Part | Qty | Purchase link | Datasheet | Notes |
|---|---|---|---|---|---|
| <img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/battery-prt-26059/battery-prt-26059.jpg" width="180" alt="SparkFun Lithium Ion Battery PRT-26059"> | SparkFun Lithium Ion Battery 1500 mAh, IEC62133 certified (PRT-26059) | 0 required; 1 optional | [SparkFun](https://www.sparkfun.com/lithium-ion-battery-1500mah-iec62133-certified.html) | [ESP32 schematic](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/RheoBoardOTS/hardware/references/datasheets/ESP32_Thing_Plus_Schematic.pdf) | 3.7 V nominal, 1500 mAh, protected pack with 2-pin JST-PH connector. For the portable build, use [Portable parts to buy](Portable-parts-to-buy). |
| <img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/ftllb220-6005/ftllb220-6005.jpg" width="180" alt="Value Plastics FTLLB220-6005 female luer panel-mount fitting"> | Value Plastics FTLLB220-6005 female luer-thread panel-mount fitting | 0 required; 1 optional | [Nordson MEDICAL](https://fluid-components.nordsonmedical.com/shop/fluid-components/Luer%20Fitting/FTLLB220-6005) | — | Optional luer fitting for the sensing tube. The assembly steps do not require it. The photo is the manufacturer's drawing of that fitting. |

Before substituting a part, check its electrical ratings, connector dimensions, tray fit and firmware compatibility against the [wiring reference](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/BuildYourOwn/RheoBoardOTS/hardware/electronic-wiring), [CAD](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/BuildYourOwn/RheoBoardOTS/cad/RheoBoardOTS_CAD), and [firmware notes](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/code/firmware/README.md). Generic purchase searches require selecting a listing with the stated specifications.

**Next:** [Parts to 3D print](Parts-to-3D-print).
