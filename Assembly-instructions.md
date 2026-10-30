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
8. [Complete the controller test](#complete-controller-test)

<a id="before-you-start"></a>

## Before you start

- Purchased parts are on [Parts to buy](Parts-to-buy). Printed parts are on [Parts to 3D print](Parts-to-3D-print).
- Wiring files: [`electronic-wiring`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/BuildYourOwn/RheoBoardOTS/hardware/electronic-wiring) and [`tube-wiring`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/BuildYourOwn/RheoBoardOTS/hardware/tube-wiring).
- Tools are on [Assembly tools](Assembly-tools).
- Solder only if a board lacks headers or an actuator lead is not fitted.
- Read [Safety](Safety) before you connect the adapter or USB.

## Power

USB powers the ESP32. The [12 V adapter](Parts-to-buy) does not power the ESP32. These steps leave the battery disconnected.

Leave the adapter unplugged from the wall until [Step 07](#first-power-on). After the [controller test](#complete-controller-test), unplug it from the wall, then disconnect USB.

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

Keep USB and the battery disconnected and the adapter unplugged while wiring and checking continuity.

<img src="https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/main/BuildYourOwn/RheoBoardOTS/hardware/electronic-wiring/wiring-control-boards.png" alt="Qwiic chain and four separate ESP32-to-PCA9685 header connections" width="900">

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
<summary>Full component wiring illustration and connection reference</summary>

**Component wiring**

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/assembly/02-component-wiring.png" alt="RheoBoardOTS component wiring with the ESP32, PCA9685, two L298N modules, pumps, valve, and power distribution" width="900">

[Full-size image](https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/assembly/02-component-wiring.png) · [Editable SVG](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/RheoBoardOTS/hardware/electronic-wiring/rheoboardots-fritzing.svg)

**Connection reference**

<img src="https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/main/BuildYourOwn/RheoBoardOTS/hardware/electronic-wiring/wiring-diagram.png" alt="Electrical wiring diagram for the ESP32, PCA9685, two L298N modules, pumps, and valve" width="900">

[Open the full-size diagram](https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/main/BuildYourOwn/RheoBoardOTS/hardware/electronic-wiring/wiring-diagram.png)

</details>

<a id="connect-drivers-and-power"></a>

## Step 03: Connect drivers and power

Keep all power disconnected. Set the jumpers before connecting the drivers, pumps, and valve.

<img src="https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/main/BuildYourOwn/RheoBoardOTS/hardware/electronic-wiring/wiring-drivers.png" alt="PCA9685 channels 10, 9 and 8 connected to two L298N modules, two pumps and one valve" width="900">

<a id="3-set-the-driver-jumpers"></a>

<a id="2c-set-the-driver-jumpers"></a>

### Set the driver jumpers

Set these jumper caps on both L298N modules before connecting signal wires. Identify the jumpers by their board labels.

| Jumper | Left L298N | Right L298N |
|---|---|---|
| `5V-EN` | Installed | Installed |
| ENA jumper cap | Removed | Removed |
| ENB jumper cap | Removed | Removed |

`5V-EN` is a jumper; the `+5 V` terminal is the module's regulator output. Keep the two modules' 5 V outputs separate from each other and from the ESP32.

<a id="4-connect-the-control-and-load-wires"></a>

<a id="2d-connect-the-control-and-load-wires"></a>

### Connect the control and load wires

Connect PCA9685 ch 10 to left ENA (PUMP1), ch 9 to right ENB (PUMP2), and ch 8 to right ENA (valve). Leave ch 11 unwired.

**Keep each L298N +5 V output separate from the other module, the ESP32, and any other 5 V source.**

<details>
<summary>Control and load connection tables</summary>

1. Connect each enable.

| From | To | Controls |
|---|---|---|
| PCA9685 channel 10 | Left L298N ENA | PUMP1, OUT1/OUT2, PWM |
| PCA9685 channel 9 | Right L298N ENB | PUMP2, OUT3/OUT4, PWM |
| PCA9685 channel 8 | Right L298N ENA | Valve, OUT1/OUT2, full-on / full-off |

Leave channel 11 unwired.

2. Connect each row. Do not connect the two modules' `+5 V` outputs together. Do not connect either `+5 V` terminal to the ESP32 or to any other 5 V source.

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

</details>

<a id="connect-the-power-wiring"></a>

<a id="5-connect-the-power-wiring"></a>

<a id="2e-connect-the-power-wiring"></a>

### Connect the power wiring

[Power distribution diagram](#check-wiring-before-power-on).

The [adapter](Parts-to-buy) is center-positive: its center contact is positive and its outer sleeve is negative (common ground).

**Confirm connector compatibility before power-on.** The ALT-1202 plug is documented as 5.5 × 2.5 mm; the SparkFun [PRT-10288](Parts-to-buy) female jack is 5.5 × 2.1 mm. Their fit is unconfirmed.

With the adapter unplugged from the wall, connect its barrel plug to the PRT-10288 jack. Connect the jack's screw terminals through the breadboard as follows:

| From | To |
|---|---|
| PRT-10288 positive screw terminal, via a breadboard | Left L298N motor-power screw and right L298N motor-power screw |
| PRT-10288 negative screw terminal, via a breadboard | Left L298N GND, right L298N GND, ESP32 GND, and PCA9685 GND |

- [ ] Jumpers, control wires, actuator leads, and power distribution match the diagrams and tables

<a id="check-wiring-before-power-on"></a>

## Step 04: Check wiring before power-on

<img src="https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/main/BuildYourOwn/RheoBoardOTS/hardware/electronic-wiring/wiring-power-check.png" alt="Power distribution through the barrel jack and breadboard to both L298N modules, with common ground and separate 5 V outputs" width="900">

<a id="check-continuity"></a>

<a id="6-check-continuity"></a>

<a id="2f-check-continuity"></a>

### Check continuity

**Keep the adapter unplugged, USB disconnected, and battery disconnected.** Leave the wiring in place and set the meter to continuity. [Continuity measurements require power to be removed](https://www.fluke.com/en-us/learn/blog/digital-multimeters/how-to-measure-resistance).

Touch one probe to each point in a row; expect continuity for every pair. These checks cover only the listed connections. For this check, do not probe between the positive terminal and ground.

| One probe | Other probe |
|---|---|
| PRT-10288 positive screw terminal | Left L298N motor-power screw |
| PRT-10288 positive screw terminal | Right L298N motor-power screw |
| PRT-10288 negative screw terminal | Left L298N GND screw |
| PRT-10288 negative screw terminal | Right L298N GND screw |
| PRT-10288 negative screw terminal | ESP32 GND pin |
| PRT-10288 negative screw terminal | PCA9685 GND |

**Check before continuing:**

- [ ] PCA9685 VCC is connected to ESP32 3V3; V+ and OE are open
- [ ] Both `5V-EN` jumpers are installed, and the ENA and ENB caps are removed on both modules
- [ ] The two modules' `+5 V` terminals are not connected to each other or to the ESP32
- [ ] With all power disconnected, the meter showed continuity on every listed pair

<a id="6-connect-the-tubing"></a>
<a id="step-03-connect-tubing"></a>

<a id="connect-tubing"></a>

## Step 05: Connect tubing

Keep USB and the battery disconnected, and the adapter unplugged.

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

1. Keep the **12 V adapter unplugged and battery disconnected**. Follow [Install firmware](Firmware#install) for the board package and libraries, then upload over USB.
2. Open Serial Monitor at **115200 baud**. Complete the [DIY startup check](Firmware#diy-startup-check), looking for the exact initialized line in the image.

- [ ] Startup check passed with no HAL initialization failure; USB stays connected

<a id="step-04-check-startup-and-power"></a>
<a id="step-04-power-on-test"></a>
<a id="step-04-check-power-and-idle-behavior"></a>
<a id="step-05-check-power-and-idle-behavior"></a>

<a id="first-power-on"></a>

## Step 07: Check power and idle behavior

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/assembly/05-first-power-on.png?v=bb1627b23f2a" alt="First power-on reference: USB powers ESP32 logic; 12 V through the barrel jack and breadboard supplies both drivers. Battery remains disconnected. Stop if anything moves with no command." width="800">

Start with the firmware startup check passed, USB connected, battery disconnected, and adapter unplugged.

The 12 V adapter feeds both L298N motor inputs directly, with no extra converters. The pumps are rated about 4.5 V and the valve about 6 V. This direct drive has been operated, including short REPs and continuous pumping. Whether that stays inside those ratings is still an open engineering question.

Keep the adapter unplugged until the plug-to-jack compatibility described in [Step 03](#connect-the-power-wiring) has been confirmed.

1. Set the panel on a stable surface with slack in its cables and tubing.
2. Plug the adapter into the wall. Keep USB connected and the battery disconnected.
3. Send no command and do not press the Qwiic Button. If either pump or the valve moves, **unplug the adapter and stop**.

**Check before continuing:**

- [ ] With no command sent, the pumps and the valve stayed still

<a id="step-05-set-up-and-run-your-first-measurement"></a>
<a id="step-05-read-pressure"></a>
<a id="step-06-read-pressure"></a>
<a id="step-06-run-the-first-rep"></a>
<a id="complete-controller-test"></a>

## Step 08: Complete the controller test

1. With the idle check passed, follow [Firmware → First REP test](Firmware#first-rep-test). It runs the pumps and valve and explains the expected Serial Monitor log.
2. When the test finishes, **unplug the adapter, then disconnect USB**. Keep the battery disconnected. The valve can remain powered after REP until power is removed.

- [ ] The linked controller test passed, and the adapter, USB, and battery are disconnected

This confirms controller completion and a stored sample count; it does not verify tubing, actuator operation, pressure accuracy, or calibration.

**Next:** [Software](Software) covers RheoData documentation status. See [Calibration and measurement](Calibration-and-measurement) for measurement guidance and [Maintenance](Maintenance) for care of the panel.
