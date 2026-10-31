Build and wire the RheoBoardOTS - DIY panel, then check its first power-on. Finish with the linked controller test on the Firmware page.

Two pumps and one valve run a [REP](What-is-REP). The ESP32 controls them through a PCA9685 and reads a Qwiic MicroPressure sensor.

## Contents

1. [Mount the components](#step-01-mount-the-components)
2. [Connect control boards](#connect-control-boards)
3. [Connect drivers and power](#connect-drivers-and-power)
4. [Check wiring before power-on](#check-wiring-before-power-on)
5. [Connect tubing](#connect-tubing)
6. [Install firmware](#install-firmware)
7. [Check power and idle behavior](#first-power-on)
8. [Run one REP and finish](#run-one-rep-and-finish)

<a id="before-you-start"></a>

## Before you start

- Purchased parts are on [Parts to buy](Parts-to-buy). Printed parts are on [Parts to 3D print](Parts-to-3D-print).
- Wiring files: [`electronic-wiring`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/BuildYourOwn/RheoBoardOTS/hardware/electronic-wiring) and [`tube-wiring`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/BuildYourOwn/RheoBoardOTS/hardware/tube-wiring).
- Tools are on [Assembly tools](Assembly-tools).
- Solder only if a board lacks headers or an actuator lead is not fitted.
- Read [Safety](Safety) before you connect the adapter or USB.

## Power

**Powered operation needs both supplies:** USB powers the ESP32 and control boards; the [12 V adapter](Parts-to-buy) powers the drivers, pumps, and valve. Keep both connected throughout the idle check and REP test.

| Stage | USB | 12 V adapter |
|---|---|---|
| Steps 01–05: assemble, wire, check continuity, connect tubing | Disconnected | Unplugged from wall |
| Step 06: upload firmware and check startup | Connected | Unplugged from wall |
| Steps 07–08: idle check and REP test | Connected | Connected and powered |
| Finished testing | Disconnect after 12 V | Unplug first |

Leave the battery disconnected throughout this guide. Continuity is an **unpowered wiring check**: the meter supplies its own test current. The powered tests begin in Step 07.

<a id="step-01-assemble-the-platform"></a>
<a id="step-01-mount-the-components"></a>

## Step 01: Mount the components

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/rheoboardots-labeled-overview.png" alt="Labeled RheoBoardOTS panel overview with pumps, valve, drivers, controller, button and pressure sensor" width="480">

*Labeled overview; wiring and tubing hidden for clarity. [Built panel photo](https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/rheoboardots-built-panel.jpg). Use Steps 02–04 for connections and wiring checks.*

1. Use the two-L298N plate, `part_01_large_two_L298N.stl` (218 × 208 × 3 mm). Put each pump in a printed holder and the valve on its bracket; zip-tie them to the plate.
2. Seat the boards in their trays as shown below. Use two L298N trays. Put the Qwiic Button in its holder.

<table>
<tr><td>ESP32 Thing Plus tray</td><td>L298N tray — use two</td></tr>
<tr><td><img src="https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/main/BuildYourOwn/RheoBoardOTS/images/ESP32_ThingPlus_tray_with_module.png" alt="CAD view of ESP32 Thing Plus seated in its tray" width="360"></td><td><img src="https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/main/BuildYourOwn/RheoBoardOTS/images/L298N_tray_with_module.png" alt="CAD view of L298N module seated in its tray" width="360"></td></tr>
<tr><td>MicroPressure tray</td><td>PCA9685 tray</td></tr>
<tr><td><img src="https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/main/BuildYourOwn/RheoBoardOTS/images/MicroPressure_tray_with_module.png" alt="CAD view of MicroPressure sensor seated in its tray" width="360"></td><td><img src="https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/main/BuildYourOwn/RheoBoardOTS/images/PCA9685_ServoDriver_tray_with_module.png" alt="CAD view of PCA9685 seated in its tray" width="360"></td></tr>
</table>

*CAD views show seating in the trays; use the board labels for wiring.*

3. Identify PUMP1 as vacuum and PUMP2 as pressure. The left L298N drives PUMP1; the right drives PUMP2 and the valve. Leave cable and tubing paths clear.

- [ ] Boards are seated, actuators are secured, and cables and tubing have a clear path

<a id="step-02-connect-electronics-and-tubing"></a>
<a id="step-02-connect-electronics-and-check-wiring"></a>
<a id="connect-control-boards"></a>

## Step 02: Connect control boards

**Component wiring**

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/assembly/02-component-wiring.png" alt="RheoBoardOTS component wiring with the ESP32, PCA9685, two L298N modules, pumps, valve, and power distribution" width="900">

[Full-size image](https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/assembly/02-component-wiring.png) · [Editable SVG](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/RheoBoardOTS/hardware/electronic-wiring/rheoboardots-fritzing.svg)

<a id="1-connect-the-qwiic-boards"></a>

<a id="2a-connect-the-qwiic-boards"></a>

### Connect the Qwiic boards

Join the ESP32 Thing Plus, Qwiic Button, and MicroPressure sensor with two Qwiic cables. The button and sensor can be in either order. The PCA9685 connects separately below.

<a id="2-connect-the-pca9685"></a>

<a id="2b-connect-the-pca9685"></a>

### Connect the PCA9685

The PCA9685 (Adafruit product 815) has no Qwiic socket. Connect four header jumpers as shown below. Leave the address jumpers unset (`0x40`).

<details>
<summary>Pin-by-pin PCA9685 connections</summary>

| ESP32 Thing Plus | PCA9685 |
|---|---|
| 3V3 | VCC |
| GND | GND |
| SDA, GPIO 23 | SDA |
| SCL, GPIO 22 | SCL |

</details>

Leave V+ and OE open.

- [ ] Qwiic boards are connected; PCA9685 has four header jumpers, with V+ and OE open

<details>
<summary>Technical wiring references</summary>

**Control boards**

<img src="https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/main/BuildYourOwn/RheoBoardOTS/hardware/electronic-wiring/wiring-control-boards.png" alt="Qwiic chain and four separate ESP32-to-PCA9685 header connections" width="900">

**Connection reference**

<img src="https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/main/BuildYourOwn/RheoBoardOTS/hardware/electronic-wiring/wiring-diagram.png" alt="Electrical wiring diagram for the ESP32, PCA9685, two L298N modules, pumps, and valve" width="900">

[Open the full-size diagram](https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/main/BuildYourOwn/RheoBoardOTS/hardware/electronic-wiring/wiring-diagram.png)

</details>

<a id="connect-drivers-and-power"></a>
<a id="3-set-the-driver-jumpers"></a>
<a id="2c-set-the-driver-jumpers"></a>
<a id="set-the-driver-jumpers"></a>
<a id="4-connect-the-control-and-load-wires"></a>
<a id="2d-connect-the-control-and-load-wires"></a>
<a id="connect-the-control-and-load-wires"></a>
<a id="connect-the-power-wiring"></a>
<a id="5-connect-the-power-wiring"></a>
<a id="2e-connect-the-power-wiring"></a>

## Step 03: Connect drivers and power

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/assembly/03-driver-detail.png" alt="PCA9685 channels 10, 9 and 8 connect to the left ENA, right ENB and right ENA; both drivers keep 5V-EN caps and remove ENA and ENB caps" width="800">

Follow the [Fritzing-style wiring picture in Step 02](#connect-control-boards) for the full wiring layout.

1. On **both L298N modules**, keep `5V-EN` installed and remove the `ENA` and `ENB` jumper caps.
2. Connect the PCA9685, drivers, pumps, and valve as pictured. Use channels **10 → left ENA**, **9 → right ENB**, and **8 → right ENA**. Leave channel 11 unwired.
3. Connect the jack's **positive** terminal through the breadboard to both motor-power inputs. Connect **negative** to the common ground shared by both drivers, ESP32, and PCA9685.

**Keep the two drivers' +5 V outputs separate from each other, the ESP32, and any other 5 V source.** `5V-EN` is the jumper; `+5 V` is the regulator output.

Confirm the plug fits the jack before power-on: the [ALT-1202 plug and PRT-10288 jack](Parts-to-buy) are listed as 5.5 × 2.5 mm and 5.5 × 2.1 mm respectively; compatibility is unconfirmed. The adapter is center-positive.

<details>
<summary>Pin-by-pin driver and power connections</summary>

**Jumper settings**

| Jumper | Left L298N | Right L298N |
|---|---|---|
| `5V-EN` | Installed | Installed |
| ENA jumper cap | Removed | Removed |
| ENB jumper cap | Removed | Removed |

**PCA9685 outputs**

| From | To | Controls |
|---|---|---|
| PCA9685 channel 10 | Left L298N ENA | PUMP1, OUT1/OUT2, PWM |
| PCA9685 channel 9 | Right L298N ENB | PUMP2, OUT3/OUT4, PWM |
| PCA9685 channel 8 | Right L298N ENA | Valve, OUT1/OUT2, full-on / full-off |

**Driver inputs and actuator leads**

Each 5 V connection below uses only that driver's own regulator output.

| From | To |
|---|---|
| Left L298N ENB | This module's GND |
| Left L298N IN3 | This module's GND |
| Left L298N IN4 | This module's GND |
| Left L298N OUT3 and OUT4 | Open |
| Left L298N 5 V output | Left L298N IN1 |
| Left L298N GND | Left L298N IN2 |
| Left L298N OUT1 and OUT2 | PUMP1 leads |
| Right L298N 5 V output | Right L298N IN1 and IN3 |
| Right L298N GND | Right L298N IN2 and IN4 |
| Right L298N OUT1 and OUT2 | Valve leads |
| Right L298N OUT3 and OUT4 | PUMP2 leads |

**Power distribution**

Connect the barrel plug to the jack and wire the screw terminals below. The adapter remains off during assembly (see [Power](#power)). Center contact is positive; outer sleeve is negative.

| From | To |
|---|---|
| PRT-10288 positive screw terminal, via a breadboard | Left L298N motor-power screw and right L298N motor-power screw |
| PRT-10288 negative screw terminal, via a breadboard | Left L298N GND, right L298N GND, ESP32 GND, and PCA9685 GND |

</details>

<a id="check-wiring-before-power-on"></a>
<a id="check-continuity"></a>
<a id="6-check-continuity"></a>
<a id="2f-check-continuity"></a>

## Step 04: Check wiring before power-on

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/assembly/04-continuity-detail.png" alt="Unpowered continuity example: meter probes touch the jack positive terminal and the left L298N motor-power screw, at opposite ends of the same supply path" width="800">

**All power disconnected for this check.** Compare the wiring with the [Step 02 picture](#connect-control-boards), then check:

- [ ] PCA9685 VCC goes to ESP32 3V3; V+ and OE are open
- [ ] Both drivers have `5V-EN` installed and `ENA`/`ENB` caps removed
- [ ] Jack polarity and common ground match the picture; the drivers' +5 V outputs stay separate
- [ ] The meter shows continuity for every pair in the table below

<details>
<summary>Continuity: where to put the meter probes</summary>

With all power disconnected, set the meter to continuity. Touch one probe to each point in a row; expect continuity for every pair. Keep the wiring in place. These checks cover the listed connections; do not probe between positive and ground for this check.

| One probe | Other probe |
|---|---|
| PRT-10288 positive screw terminal | Left L298N motor-power screw |
| PRT-10288 positive screw terminal | Right L298N motor-power screw |
| PRT-10288 negative screw terminal | Left L298N GND screw |
| PRT-10288 negative screw terminal | Right L298N GND screw |
| PRT-10288 negative screw terminal | ESP32 GND pin |
| PRT-10288 negative screw terminal | PCA9685 GND |

[Meter reference: continuity measurements require power to be removed](https://www.fluke.com/en-us/learn/blog/digital-multimeters/how-to-measure-resistance).

</details>

<a id="6-connect-the-tubing"></a>
<a id="step-03-connect-tubing"></a>

<a id="connect-tubing"></a>

## Step 05: Connect tubing

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/assembly/03-tubing-pca9685.png?v=70cfe6062158" alt="PUMP1 side port to valve metal pole; PUMP2 tubing port to plastic pole; common through a tee to sensor and sensing tube. PCA9685 channel 8 selects the valve path." width="800">

1. Connect the two pumps to the valve ports shown. Leave the unused pump ports open to atmosphere.
2. Connect the valve common through a tee to the MicroPressure sensor and the sensing tube.

The ZR370-02PM draws air through its side port and pushes it out its tubing port. Reversing motor wires does not reverse that airflow. See [Tube ports](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/RheoBoardOTS/hardware/tube-wiring/README.md) to identify them.

<details>
<summary>Tube connection table</summary>

| From | To |
|---|---|
| PUMP1 side port (inlet) | Valve metal pole |
| PUMP1 tubing port (outlet) | Open to atmosphere |
| PUMP2 tubing port (outlet) | Valve plastic pole |
| PUMP2 side port (inlet) | Open to atmosphere |
| Valve common | Tee |
| One tee branch | MicroPressure sensor port |
| Other tee branch | Sensing tube |

</details>

- [ ] Tubes match the diagram and unused pump ports are open

<a id="step-03-install-firmware"></a>
<a id="step-04-install-firmware"></a>

<a id="install-firmware"></a>

## Step 06: Install firmware

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/assembly/04-firmware-startup.png?v=bf487c6f5582" alt="Firmware setup reference: open RheoBoardOTS.ino, choose SparkFun ESP32 Thing Plus and its USB port, upload with 12 V off, and find the initialized line at 115200 baud." width="800">

1. **USB power only for this step.** Follow [Install firmware](Firmware#install) for the board package and libraries, then upload. The 12 V supply stays off because startup briefly pulses the actuator outputs.
2. Open Serial Monitor at **115200 baud**. Complete the [DIY startup check](Firmware#diy-startup-check), looking for the exact initialized line in the image.

- [ ] Startup check passed with no HAL initialization failure; USB stays connected

<a id="step-04-check-startup-and-power"></a>
<a id="step-04-power-on-test"></a>
<a id="step-04-check-power-and-idle-behavior"></a>
<a id="step-05-check-power-and-idle-behavior"></a>

<a id="first-power-on"></a>

## Step 07: Check power and idle behavior

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/assembly/05-first-power-on.png?v=bb1627b23f2a" alt="First power-on reference: USB powers ESP32 logic; 12 V through the barrel jack and breadboard supplies both drivers. Battery remains disconnected. Stop if anything moves with no command." width="800">

Start after the firmware startup check passes, with USB still connected. This step turns on the actuator supply.

The 12 V adapter feeds both L298N motor inputs directly, with no extra converters. The pumps are rated about 4.5 V and the valve about 6 V. This direct drive has been operated, including short REPs and continuous pumping. Whether that stays inside those ratings is still an open engineering question.

Before switching on, confirm the plug-to-jack fit described in [Step 03](#connect-the-power-wiring).

1. Set the panel on a stable surface with slack in its cables and tubing.
2. Plug the adapter into the wall. **Keep USB and 12 V connected through Step 08.**
3. Send no command and do not press the Qwiic Button. If either pump or the valve moves, **unplug the adapter and stop**.

**Check before continuing:**

- [ ] With no command sent, the pumps and the valve stayed still

<a id="step-05-set-up-and-run-your-first-measurement"></a>
<a id="step-05-read-pressure"></a>
<a id="step-06-read-pressure"></a>
<a id="step-06-run-the-first-rep"></a>
<a id="complete-controller-test"></a>

<a id="step-08-complete-the-controller-test"></a>
<a id="run-one-rep-and-finish"></a>

## Step 08: Run one REP and finish

1. With **USB and 12 V connected**, follow [Firmware → First REP test](Firmware#first-rep-test) to run one REP. The log should show `#REP_END` and a sample count greater than zero.
2. **When testing is finished**, unplug the **12 V adapter**, then disconnect **USB**.

- [ ] REP log complete and power disconnected

**Next:** See [Software](Software) for RheoData recording and export documentation status, or [Maintenance](Maintenance) for care of the panel.
