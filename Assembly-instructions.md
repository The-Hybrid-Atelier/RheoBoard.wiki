Build the DIY panel with two pumps, one valve, two L298N drivers and an Adafruit 815 PCA9685. The final step runs one [REP](What-is-REP).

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

- Gather the [purchased parts](Parts-to-buy), [printed parts](Parts-to-3D-print) and [assembly tools](Assembly-tools). See the [electrical](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/BuildYourOwn/RheoBoardOTS/hardware/electronic-wiring) and [tubing](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/BuildYourOwn/RheoBoardOTS/hardware/tube-wiring) diagrams for connections.
- Keep USB and the 12 V adapter unplugged while wiring. Leave the optional battery disconnected throughout assembly and testing. [Safety](Safety).
- Solder any missing PCA9685 headers (GND/VCC/SDA/SCL and outputs 8–10) and fit the actuator leads before mounting. The Adafruit 815 includes the 220 Ω output resistors.

<a id="step-01-assemble-the-platform"></a>
<a id="step-01-mount-the-components"></a>

## Step 01: Mount the components

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/rheoboardots-labeled-overview.png?v=b43b52849bda" alt="Labeled RheoBoardOTS panel overview with pumps, valve, drivers, controller, button and pressure sensor" width="480">

[Photo of the assembled panel](https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/rheoboardots-built-panel.jpg).

1. Zip-tie the two pumps in their holders and the valve in its bracket to the two-L298N plate (`part_01_large_two_L298N.stl`, 218 × 208 × 3 mm).
2. Seat the ESP32 Thing Plus, PCA9685, MicroPressure sensor and both L298N drivers in their trays. Put the Qwiic Button in its holder.

<table>
<tr><td>ESP32 Thing Plus tray</td><td>L298N tray — use two</td></tr>
<tr><td><img src="https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/main/BuildYourOwn/RheoBoardOTS/images/ESP32_ThingPlus_tray_with_module.png" alt="CAD view of ESP32 Thing Plus seated in its tray" width="360"></td><td><img src="https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/main/BuildYourOwn/RheoBoardOTS/images/L298N_tray_with_module.png" alt="CAD view of L298N module seated in its tray" width="360"></td></tr>
<tr><td>MicroPressure tray</td><td>PCA9685 tray</td></tr>
<tr><td><img src="https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/main/BuildYourOwn/RheoBoardOTS/images/MicroPressure_tray_with_module.png" alt="CAD view of MicroPressure sensor seated in its tray" width="360"></td><td><img src="https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/main/BuildYourOwn/RheoBoardOTS/images/PCA9685_ServoDriver_tray_with_module.png" alt="CAD view of PCA9685 seated in its tray" width="360"></td></tr>
</table>

3. Label **PUMP1 (vacuum)** and **PUMP2 (pressure)**. D1, the left L298N, drives PUMP1. D2, the right L298N, drives PUMP2 and the valve.
4. Place the breadboard and barrel jack within reach of both drivers. Keep USB, screw terminals and tubing accessible.

<a id="step-02-connect-electronics-and-tubing"></a>
<a id="step-02-connect-electronics-and-check-wiring"></a>
<a id="connect-control-boards"></a>

## Step 02: Connect control boards

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/assembly/02-component-wiring.png?v=3b3a40abf3ba" alt="RheoBoardOTS component wiring with the ESP32, PCA9685, two L298N modules, pumps, valve, and power distribution" width="900">

[Full-size image](https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/assembly/02-component-wiring.png?v=3b3a40abf3ba) · [Editable SVG](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/RheoBoardOTS/hardware/electronic-wiring/rheoboardots-fritzing.svg)

<a id="1-connect-the-qwiic-boards"></a>

<a id="2a-connect-the-qwiic-boards"></a>

### Connect the Qwiic boards

Use two Qwiic cables. Connect the ESP32 Thing Plus to the Qwiic Button, then the button’s spare port to the MicroPressure sensor. Leave slack at each socket.

<a id="2-connect-the-pca9685"></a>

<a id="2b-connect-the-pca9685"></a>

### Connect the PCA9685

Plug the **CAB-17261 Qwiic-to-female-jumper cable** into the sensor’s spare port. Connect the four leads to the PCA9685 control header. Leave the address jumpers open (`0x40`).

| Qwiic-to-jumper cable from MicroPressure | PCA9685 |
|---|---|
| Red · 3.3 V | VCC |
| Black · GND | GND |
| Blue · SDA | SDA |
| Yellow · SCL | SCL |

Leave **OE and V+** open, including the V+ power terminal. Qwiic supplies VCC and GND.

<details>
<summary>Technical wiring references</summary>

**Control boards**

<img src="https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/main/BuildYourOwn/RheoBoardOTS/hardware/electronic-wiring/wiring-control-boards.png?v=5152eb236746" alt="Qwiic chain with a sensor-to-PCA9685 Qwiic-to-jumper cable" width="900">

**Connection reference**

<img src="https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/main/BuildYourOwn/RheoBoardOTS/hardware/electronic-wiring/wiring-diagram.png?v=2a2f03b8c41f" alt="Electrical wiring diagram for the ESP32, PCA9685, two L298N modules, pumps, and valve" width="900">

[Open the full-size diagram](https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/main/BuildYourOwn/RheoBoardOTS/hardware/electronic-wiring/wiring-diagram.png?v=2a2f03b8c41f)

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

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/assembly/03-driver-detail.png?v=653e3e0d5b99" alt="Photo reference showing L298N 5V-EN cap to keep, ENA and ENB caps to remove, and PCA9685 PWM pins 8, 9 and 10" width="900">

[Full wiring diagram (Step 02)](#connect-control-boards).

1. On **both L298N modules**, keep `5V-EN` installed and remove the `ENA` and `ENB` jumper caps.
2. Run three female-to-female leads from the PCA9685 **PWM signal row**. Connect **10 → left ENA**, **9 → right ENB** and **8 → right ENA**. Leave channel 11 open.
3. Wire the driver inputs and actuator leads as listed in the pin-by-pin table below.
4. Connect the barrel jack’s **positive** screw terminal through the breadboard to both L298N **motor-power inputs**.
5. Connect the jack’s **negative** screw terminal through the breadboard to both L298N **GND** terminals.

With power disconnected, use a continuity meter to identify connected breadboard holes and any split buses. Keep positive and negative on separate groups.

**Keep each driver’s +5 V regulator output separate from the other driver, the ESP32 and other 5 V sources.**

Use a matching 12 V, 2 A center-positive supply and jack. The listed [ALT-1202 plug and PRT-10288 jack](Parts-to-buy#power-and-cables) have different inner diameters (2.5 and 2.1 mm respectively, both 5.5 mm outer). Check for a secure electrical fit before applying power.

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

The jack’s center contact is positive and its sleeve is negative. Leave the adapter unplugged until Step 07.

| From | To |
|---|---|
| Barrel jack positive screw terminal, via a breadboard | Left L298N motor-power screw and right L298N motor-power screw |
| Barrel jack negative screw terminal, via a breadboard | Left L298N GND and right L298N GND |

</details>

<a id="check-wiring-before-power-on"></a>
<a id="check-continuity"></a>
<a id="6-check-continuity"></a>
<a id="2f-check-continuity"></a>

## Step 04: Check wiring before power-on

Unplug USB and the 12 V adapter before these checks.

- Compare the Qwiic and PWM leads with the [wiring diagram](#connect-control-boards). Leave PCA9685 V+ and OE open.
- Check the L298N jumper caps, inputs and actuator leads against Step 03, including the unused left-driver pins.
- Check jack polarity and continuity to both drivers. Verify that the breadboard power rails have no short and that each driver’s +5 V output is isolated from the other driver and the ESP32.
- Confirm the PCA9685 and both drivers share the [required signal-ground reference](Safety#diy-panel). Tighten loose wires and remove stray strands.

<a id="6-connect-the-tubing"></a>
<a id="step-03-connect-tubing"></a>

<a id="connect-tubing"></a>

## Step 05: Connect tubing

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/assembly/03-tubing-pca9685.png?v=c0d103a2155a" alt="Photo tubing guide: PUMP1 side inlet to valve metal end, PUMP2 end outlet to valve plastic end, and flanged common port through a tee to the MicroPressure sensor and sensing tube; unused pump ports stay open" width="900">

[Full-size tubing diagram](https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/assembly/03-tubing-pca9685.png?v=c0d103a2155a)

Use **3 mm-ID, 5 mm-OD silicone tubing** and one [tee](Parts-to-buy#sensing). Cut each run with enough slack to avoid kinks. Keep the pumps and sensor branch dry.

Connect the vacuum pump’s side inlet to the valve’s metal end and the pressure pump’s end outlet to its plastic end. Tee the middle flanged port to the sensor and sensing tube. For a GL45 bottle, use the [printed cap, sensing tube and 3 mm hose connector](Sensing-Setup).

The unused pump ports vent to atmosphere. Reversing the ZR370-02PM motor leads does not reverse airflow. [Tube ports](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/RheoBoardOTS/hardware/tube-wiring/README.md).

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

<a id="step-03-install-firmware"></a>
<a id="step-04-install-firmware"></a>

<a id="install-firmware"></a>

## Step 06: Install firmware

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/assembly/04-firmware-startup.png?v=1c1aec0d9db5" alt="Firmware setup reference: open RheoBoardOTS.ino, choose SparkFun ESP32 Thing Plus and its USB port, upload with 12 V off, and find the initialized line at 115200 baud." width="800">

1. **Use USB power only** and a data-capable micro-USB cable. Leave 12 V unplugged from the wall because startup briefly pulses channels 9 and 8. Open `code/firmware/RheoBoardOTS/RheoBoardOTS.ino` with the default DIY profile and follow [Install firmware](Firmware#install).
2. At **115200 baud**, follow the [DIY startup check](Firmware#diy-startup-check). Look for `RheoBoardOTS initialized. Send rheo/api for supported commands.` and check for hardware initialization failures.
3. Check for the `Qwiic button ready` message. If the button is reported missing, disconnect USB before checking its cables, then repeat startup with USB only.

In boot messages, “header jumpers” means the four leads from the sensor cable in Step 02. Disconnect 12 V before any reset or re-upload.

<a id="step-04-check-startup-and-power"></a>
<a id="step-04-power-on-test"></a>
<a id="step-04-check-power-and-idle-behavior"></a>
<a id="step-05-check-power-and-idle-behavior"></a>

<a id="first-power-on"></a>

## Step 07: Check power and idle behavior

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/assembly/05-first-power-on.png?v=8957ad6e6dcc" alt="Photo power guide: computer USB to the ESP32 micro-USB socket, and 12 V adapter through barrel jack and breadboard to both L298N motor-power inputs; keep controls idle" width="900">

After a successful startup, keep USB connected to power the control boards. The 12 V adapter feeds both L298N motor inputs directly. The pumps are rated about 4.5 V and the valve about 6 V. Verify [plug and jack fit](#connect-the-power-wiring) before connecting the adapter.

1. Set the panel on a stable surface with slack in its cables and tubing.
2. With the adapter still unplugged from the wall, insert its barrel plug into the matching jack.
3. Plug the adapter into the wall. **Keep USB and 12 V connected for the Step 08 test.**
4. Send no command and do not press the Qwiic Button. If either pump or the valve moves, or a component becomes excessively hot, **unplug the adapter and stop**.

<a id="step-05-set-up-and-run-your-first-measurement"></a>
<a id="step-05-read-pressure"></a>
<a id="step-06-read-pressure"></a>
<a id="step-06-run-the-first-rep"></a>
<a id="complete-controller-test"></a>

<a id="step-08-complete-the-controller-test"></a>
<a id="run-one-rep-and-finish"></a>

## Step 08: Run one REP and finish

1. With **USB and 12 V connected**, follow [Firmware → First REP test](Firmware#first-rep-test) to run one REP and check its log.
2. At the end of that test, unplug the **12 V adapter first**, then disconnect **USB**. The valve can remain energized after `#REP_END`; removing 12 V cuts its coil power.

A completed log with a positive sample count confirms the controller finished. Check tubing fit and pressure calibration separately.

[RheoData recording and export](Software) · [Panel maintenance](Maintenance)
