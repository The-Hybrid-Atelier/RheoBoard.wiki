Build and wire the RheoBoardOTS - DIY panel, then check its first power-on. Finish with the linked controller test on the Firmware page.

These steps assemble one current RheoBoardOTS DIY panel: **two pumps, one valve, two L298N modules, and one Adafruit 815 PCA9685 breakout**. The ESP32 reads the Qwiic MicroPressure sensor and controls a [REP](What-is-REP) through the drivers.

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
- Prepare two Qwiic-to-Qwiic cables, one Qwiic-to-female-jumper cable (CAB-17261), three female-to-female PWM leads, driver-input jumpers, hookup wire, and zip ties from [Parts to buy](Parts-to-buy).
- Have the 12 V, 2 A center-positive adapter, a matching female barrel-jack-to-screw-terminal connector, one breadboard, and a data-capable micro-USB cable ready.
- Keep USB and the 12 V adapter disconnected while assembling and wiring. Leave the optional battery disconnected throughout these steps. See [Safety](Safety).
- Solder the PCA9685’s supplied headers if they are not fitted: the control header for GND/VCC/SDA/SCL and the output header covering channels 8–10. Fit any missing actuator leads before mounting. The 220 Ω output resistors are already on the Adafruit 815 board.

<a id="step-01-assemble-the-platform"></a>
<a id="step-01-mount-the-components"></a>

## Step 01: Mount the components

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/rheoboardots-labeled-overview.png?v=045aec1a9305" alt="Labeled RheoBoardOTS panel overview with pumps, valve, drivers, controller, button and pressure sensor" width="480">

*Labeled overview; wiring and tubing hidden for clarity. [Built panel photo](https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/rheoboardots-built-panel.jpg). Use Steps 02–04 for connections and wiring checks.*

1. Use the two-L298N plate, `part_01_large_two_L298N.stl` (218 × 208 × 3 mm). Put each pump in a printed holder and the valve on its bracket; zip-tie them to the plate.
2. Seat one ESP32 Thing Plus, one PCA9685, one MicroPressure sensor, and two L298N modules in their respective trays. Put the Qwiic Button in its holder.

<table>
<tr><td>ESP32 Thing Plus tray</td><td>L298N tray — use two</td></tr>
<tr><td><img src="https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/main/BuildYourOwn/RheoBoardOTS/images/ESP32_ThingPlus_tray_with_module.png" alt="CAD view of ESP32 Thing Plus seated in its tray" width="360"></td><td><img src="https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/main/BuildYourOwn/RheoBoardOTS/images/L298N_tray_with_module.png" alt="CAD view of L298N module seated in its tray" width="360"></td></tr>
<tr><td>MicroPressure tray</td><td>PCA9685 tray</td></tr>
<tr><td><img src="https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/main/BuildYourOwn/RheoBoardOTS/images/MicroPressure_tray_with_module.png" alt="CAD view of MicroPressure sensor seated in its tray" width="360"></td><td><img src="https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/main/BuildYourOwn/RheoBoardOTS/images/PCA9685_ServoDriver_tray_with_module.png" alt="CAD view of PCA9685 seated in its tray" width="360"></td></tr>
</table>

*CAD views show seating in the trays; use the board labels for wiring.*

3. Label the pumps: **PUMP1 = vacuum**, **PUMP2 = pressure**. In the wiring picture, **D1/left L298N** drives PUMP1; **D2/right L298N** drives PUMP2 and the valve.
4. Position the breadboard and barrel-jack connector within reach of both drivers. Leave the USB socket, screw terminals, cable paths and tubing paths accessible.

- [ ] Boards are seated, actuators are secured, and cables and tubing have a clear path

<a id="step-02-connect-electronics-and-tubing"></a>
<a id="step-02-connect-electronics-and-check-wiring"></a>
<a id="connect-control-boards"></a>

## Step 02: Connect control boards

**Component wiring**

Current panel connections.

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/assembly/02-component-wiring.png?v=3b3a40abf3ba" alt="RheoBoardOTS component wiring with the ESP32, PCA9685, two L298N modules, pumps, valve, and power distribution" width="900">

[Full-size image](https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/assembly/02-component-wiring.png?v=3b3a40abf3ba) · [Editable SVG](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/RheoBoardOTS/hardware/electronic-wiring/rheoboardots-fritzing.svg)

<a id="1-connect-the-qwiic-boards"></a>

<a id="2a-connect-the-qwiic-boards"></a>

### Connect the Qwiic boards

1. Connect one Qwiic cable from the ESP32 Thing Plus to the Qwiic Button.
2. Connect the second Qwiic cable from the button’s spare port to the MicroPressure sensor.

Choose cable lengths that reach without pulling on the sockets. The sensor’s remaining Qwiic port is for the PCA9685 connection below.

<a id="2-connect-the-pca9685"></a>

<a id="2b-connect-the-pca9685"></a>

### Connect the PCA9685

Plug the **Qwiic-to-female-jumper cable (CAB-17261)** into the MicroPressure sensor’s spare Qwiic port. Connect its four female ends to the fitted PCA9685 control header as listed below. Leave the address solder jumpers open (`0x40`).

| Qwiic-to-jumper cable from MicroPressure | PCA9685 |
|---|---|
| Red · 3.3 V | VCC |
| Black · GND | GND |
| Blue · SDA | SDA |
| Yellow · SCL | SCL |

Leave **V+ and OE open**, including the PCA9685 V+ power terminal. VCC receives 3.3 V through Qwiic. PCA9685 GND also comes through this cable.

- [ ] Qwiic chain reaches the PCA9685 through the sensor’s breakout cable; V+ and OE are open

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

Follow the [Fritzing-style wiring picture in Step 02](#connect-control-boards) for the full wiring layout.

1. On **both L298N modules**, keep `5V-EN` installed and remove the `ENA` and `ENB` jumper caps.
2. Use three female-to-female leads from the PCA9685 **PWM signal row**: **10 → left ENA**, **9 → right ENB**, and **8 → right ENA**. Leave channel 11 unwired.
3. Connect each driver’s input pins and actuator leads using the table below. The left driver’s unused ENB, IN3 and IN4 go to that driver’s GND; its OUT3/OUT4 stay open.
4. Connect the barrel jack’s **positive** screw terminal through the breadboard to both L298N **motor-power inputs**.
5. Connect the jack’s **negative** screw terminal through the breadboard to both L298N **GND** terminals.

Use the pin labels on your modules. The breadboard picture shows a mini board; a board with power buses has a different hole layout. With power disconnected, use a continuity meter to identify connected groups and any split power buses. Keep positive and negative on separate groups.

**Keep the two drivers' +5 V outputs separate from each other, the ESP32, and any other 5 V source.** `5V-EN` is the jumper; `+5 V` is the regulator output.

Confirm a secure electrical fit between the plug and jack before power-on: the [ALT-1202 plug and PRT-10288 jack](Parts-to-buy#power-and-cables) are listed as 5.5 × 2.5 mm and 5.5 × 2.1 mm respectively. Select a matching connector if needed. The adapter is center-positive.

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

Wire the jack’s screw terminals with the adapter disconnected. Center contact is positive; outer sleeve is negative. Connect the adapter in Step 07.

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

- With all power disconnected, compare the connections with the [Step 02 wiring picture](#connect-control-boards).
- Check the sensor’s Qwiic-to-jumper cable reaches PCA9685 GND, VCC (3.3 V), SDA, and SCL; leave V+ and OE open.
- Check both drivers have `5V-EN` installed and `ENA`/`ENB` jumper caps removed.
- Check the three PWM leads use the signal row and match channels 10/9/8 to left ENA/right ENB/right ENA.
- Check left ENB, IN3 and IN4 are tied to left GND, and left OUT3/OUT4 are open.
- Check jack positive connects to both motor-power inputs, and jack negative connects to both L298N GND terminals.
- Keep each driver's +5 V output separate from the other driver and the ESP32.
- Check that the breadboard’s positive and negative groups are separate, with no short between them.
- Confirm the PCA9685 and L298N have the shared signal-ground reference required by [Safety → DIY panel](Safety#diy-panel) before applying driver power.
- Check wires are secure and no loose strands bridge adjacent terminals.

<a id="6-connect-the-tubing"></a>
<a id="step-03-connect-tubing"></a>

<a id="connect-tubing"></a>

## Step 05: Connect tubing

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/assembly/03-tubing-pca9685.png?v=c0d103a2155a" alt="Photo tubing guide: PUMP1 side inlet to valve metal end, PUMP2 end outlet to valve plastic end, and flanged common port through a tee to the MicroPressure sensor and sensing tube; unused pump ports stay open" width="900">

[Open full-size figure](https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/assembly/03-tubing-pca9685.png?v=c0d103a2155a)

Use the **3 mm-ID, 5 mm-OD silicone tubing** and one tee from [Parts to buy](Parts-to-buy#sensing). Cut each run to reach without kinks or tension.

1. Connect PUMP1’s **side inlet** to the valve’s **metal-end port**.
2. Connect PUMP2’s **end outlet** to the valve’s **plastic-end port**.
3. Connect the valve’s **middle, flanged common port** to the tee.
4. Connect one tee branch to the MicroPressure sensor port.
5. Connect the other branch to the sensing tube. For the GL45 arrangement, use the printed cap, sensing tube and 3 mm hose connector on [Sensing Setup](Sensing-Setup).

Leave PUMP1’s end outlet and PUMP2’s side inlet open to atmosphere. Keep the sensor branch and pumps dry.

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

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/assembly/04-firmware-startup.png?v=1c1aec0d9db5" alt="Firmware setup reference: open RheoBoardOTS.ino, choose SparkFun ESP32 Thing Plus and its USB port, upload with 12 V off, and find the initialized line at 115200 baud." width="800">

1. **USB power only for this step.** Open `code/firmware/RheoBoardOTS/RheoBoardOTS.ino` with the default **DIY profile**. Follow [Install firmware](Firmware#install) for the board package, libraries and upload. Leave the 12 V adapter unplugged from the wall: startup briefly pulses channels 9 and 8.
2. Open Serial Monitor at **115200 baud**. Complete the [DIY startup check](Firmware#diy-startup-check), looking for `RheoBoardOTS initialized. Send rheo/api for supported commands.` and no hardware-initialization failure.
3. Check for the `Qwiic button ready` message. If the button is reported missing, disconnect USB before checking its cables, then repeat startup with USB only.

Some boot messages call the PCA9685 connection “header jumpers”; these are the jumper ends of the sensor’s Qwiic breakout cable in Step 02. Keep the documented cable route. Disconnect 12 V before any reset or re-upload.

- [ ] Startup check passed with no HAL initialization failure; USB stays connected

<a id="step-04-check-startup-and-power"></a>
<a id="step-04-power-on-test"></a>
<a id="step-04-check-power-and-idle-behavior"></a>
<a id="step-05-check-power-and-idle-behavior"></a>

<a id="first-power-on"></a>

## Step 07: Check power and idle behavior

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/assembly/05-first-power-on.png?v=8957ad6e6dcc" alt="Photo power guide: computer USB to the ESP32 micro-USB socket, and 12 V adapter through barrel jack and breadboard to both L298N motor-power inputs; keep controls idle" width="900">

After the firmware startup check passes, leave USB connected to power the ESP32 and control boards. Connect the 12 V adapter below to power the drivers, pumps, and valve.

The 12 V adapter feeds both L298N motor inputs directly, with no extra converters. The pumps are rated about 4.5 V and the valve about 6 V.

Before switching on, confirm the plug-to-jack fit described in [Step 03](#connect-the-power-wiring).

1. Set the panel on a stable surface with slack in its cables and tubing.
2. With the adapter still unplugged from the wall, insert its barrel plug into the matching jack.
3. Plug the adapter into the wall. **Keep USB and 12 V connected for the Step 08 test.**
4. Send no command and do not press the Qwiic Button. If either pump or the valve moves, or a component becomes excessively hot, **unplug the adapter and stop**.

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

1. With **USB and 12 V connected**, follow [Firmware → First REP test](Firmware#first-rep-test) to run one REP and check its log.
2. At the end of that test, unplug the **12 V adapter first**, then disconnect **USB**. The valve can remain energized after `#REP_END`; removing 12 V cuts its coil power.

A completed log and positive sample count confirm controller completion, not tubing fit, pressure accuracy or calibration.

- [ ] REP log complete and power disconnected

**Next:** See [Software](Software) for RheoData recording and export documentation status, or [Maintenance](Maintenance) for care of the panel.
