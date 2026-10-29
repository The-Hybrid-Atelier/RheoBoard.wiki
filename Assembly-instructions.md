This page mounts the parts, connects the electronics and the tubing, and checks the RheoBoardOTS - DIY panel. It ends when the hardware is assembled, the firmware has started, and USB Serial Monitor shows the end-of-REP lines.

Two air pumps and one valve run a REP ([What is REP?](What-is-REP)). An ESP32 drives them through an Adafruit PCA9685, and a Qwiic MicroPressure sensor reads the pressure. Solder only when a board has no headers, or an actuator lead is not fitted.

## Contents

1. [Mount the components](#step-01-mount-the-components)
2. [Connect electronics and check wiring](#step-02-connect-electronics-and-check-wiring)
3. [Connect tubing](#step-03-connect-tubing)
4. [Install firmware](#step-04-install-firmware)
5. [Check power and idle behavior](#step-05-check-power-and-idle-behavior)
6. [Read pressure](#step-06-read-pressure)

<a id="before-you-start"></a>

## Before you start

- Purchased parts are on [Parts to buy](Parts-to-buy). Printed parts are on [Parts to 3D print](Parts-to-3D-print).
- Wiring files: [`electronic-wiring`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/BuildYourOwn/RheoBoardOTS/hardware/electronic-wiring) and [`tube-wiring`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/BuildYourOwn/RheoBoardOTS/hardware/tube-wiring).
- Tools are on [Assembly tools](Assembly-tools).
- Read [Safety](Safety) before you connect the adapter or USB.

## Power

USB powers the ESP32. The [12 V adapter](Parts-to-buy) does not power the ESP32. These steps leave the battery disconnected.

Leave the adapter unplugged from the wall until [Step 05](#step-05-check-power-and-idle-behavior). After the pressure reading in [Step 06](#step-06-read-pressure), unplug it from the wall, then disconnect USB.

<a id="step-01-assemble-the-platform"></a>
<a id="step-01-mount-the-components"></a>

## Step 01: Mount the components

Use the two-L298N plate, `part_01_large_two_L298N.stl`, 218 × 208 × 3 mm. Use two printed pump holders.

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/rheoboardots-built-panel.jpg" alt="Built RheoBoardOTS panel: ESP32, two L298N modules, PCA9685, MicroPressure sensor, Qwiic button, two pumps, and the valve." width="720">

*Current built panel. This photo is not the wiring diagram.*

**Actions:**

1. Use one pump as PUMP1, the vacuum pump, and the other pump as PUMP2, the pressure pump. The left L298N drives only PUMP1. The right L298N drives the valve and PUMP2.
2. Put PUMP1 in one printed pump holder and PUMP2 in the other. Put the valve on the valve bracket.
3. Join the two pump holders and the valve bracket to the plate with zip ties.
4. Seat the ESP32 Thing Plus in `ESP32_ThingPlus_tray`. Seat each L298N in an `L298N_tray`. Print that tray twice. Seat the PCA9685 in `PCA9685_ServoDriver_tray`. Seat the MicroPressure sensor in `MicroPressure_tray`.
5. Seat the Qwiic button in the printed holder shown in the build photo.
6. Leave a clear path for the cables and the tubing.

**Check before continuing:**

- [ ] The ESP32, both L298N modules, the PCA9685, and the MicroPressure sensor are in their trays
- [ ] The Qwiic button is in the printed holder shown in the photo
- [ ] The pump holders and the valve bracket are zip-tied to the plate
- [ ] Cable and tube paths are clear

<a id="step-02-connect-electronics-and-tubing"></a>
<a id="step-02-connect-electronics-and-check-wiring"></a>

## Step 02: Connect electronics and check wiring

Keep USB disconnected, the battery disconnected, and the adapter unplugged from the wall while you wire and while you check continuity.

<img src="https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/main/BuildYourOwn/RheoBoardOTS/hardware/electronic-wiring/wiring-diagram.png" alt="Electrical wiring diagram for the ESP32, PCA9685, two L298N modules, pumps, and valve" width="720">

[Open the full-size diagram](https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/main/BuildYourOwn/RheoBoardOTS/hardware/electronic-wiring/wiring-diagram.png)

### 1. Connect the Qwiic boards

Two Qwiic cables join the ESP32, the Qwiic Button, and the MicroPressure sensor. The order of the button and the sensor does not matter. The PCA9685 is not on this chain. Addresses are on [Firmware](Firmware#i2c-addresses).

1. Connect the ESP32 Thing Plus, the Qwiic Button, and the MicroPressure sensor with two Qwiic cables.

### 2. Connect the PCA9685

Adafruit product 815 has no Qwiic socket. Use four header jumpers. No address jumpers. The address is `0x40`. Product 815 has 220 ohm resistors in series with its outputs.

| ESP32 Thing Plus | PCA9685 |
|---|---|
| 3V3 | VCC |
| GND | GND |
| SDA, GPIO 23 | SDA |
| SCL, GPIO 22 | SCL |

Leave V+ open. Leave OE open.

### 3. Set the driver jumpers

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/step02-driver-jumpers.png" alt="Both L298N modules with the 5V-EN cap installed and the ENA and ENB caps removed." width="720">

*This illustration does not show where the jumpers sit on the board.*

Set the jumper caps before you connect the signal wires.

1. Set the caps to this table on both modules.

| Jumper | Left L298N | Right L298N |
|---|---|---|
| `5V-EN` | Installed | Installed |
| ENA jumper cap | Removed | Removed |
| ENB jumper cap | Removed | Removed |

The installed `5V-EN` cap is the jumper. The `+5 V` terminal is that module's regulator output. The two 5 V outputs stay separate from each other and from the ESP32.

### 4. Connect the control and load wires

1. Connect each enable.

| From | To | Controls |
|---|---|---|
| PCA9685 channel 10 | Left L298N ENA | PUMP1, OUT1/OUT2, PWM |
| PCA9685 channel 9 | Right L298N ENB | PUMP2, OUT3/OUT4, PWM |
| PCA9685 channel 8 | Right L298N ENA | Valve, OUT1/OUT2, full-on / full-off |

Leave channel 11 unwired. A finished REP leaves channel 8 full-on until the sketch releases it.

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

<a id="connect-the-power-wiring"></a>

### 5. Connect the power wiring

The [adapter](Parts-to-buy) plug is center-positive. The center contact is positive. The outer sleeve is negative.

The wall-adapter barrel plug goes into the female jack on the SparkFun DC Barrel Jack Adapter - Female ([PRT-10288](Parts-to-buy)). The PRT-10288 screw terminals connect to a breadboard. The breadboard connects to both L298N motor-power screws. The ALT-1202 plug is documented as 5.5 mm outside and 2.5 mm inside. The PRT-10288 jack is 5.5×2.1 mm. Whether that plug fits that jack is unconfirmed. Confirm this plug-to-jack fit before proceeding to power-on in [Step 05](#step-05-check-power-and-idle-behavior).

1. Connect each row. The center contact is positive and goes to both L298N motor-power inputs. The outer sleeve is negative and goes into the common ground: both L298N GND screws, the ESP32 GND pin, and the PCA9685 GND.

| From | To |
|---|---|
| PRT-10288 positive screw terminal, via a breadboard | Left L298N motor-power screw and right L298N motor-power screw |
| PRT-10288 negative screw terminal, via a breadboard | Left L298N GND, right L298N GND, ESP32 GND, and PCA9685 GND |

The outer-sleeve connection is the common ground.

<a id="check-continuity"></a>

### 6. Check continuity

With the adapter unplugged from the wall, USB disconnected, and the battery disconnected, set the meter to continuity. Leave the power wiring connected. One probe can touch a PRT-10288 screw terminal. The other probe touches an L298N screw, the ESP32 GND pin, or the PCA9685 GND when the pair lists that point. [Remove power before this measurement](https://www.fluke.com/en-us/learn/blog/digital-multimeters/how-to-measure-resistance).

Expect continuity for every listed pair. This checks only those connections, not the whole circuit. Do not probe from the PRT-10288 positive screw terminal to a GND screw or to the ESP32 GND pin.

1. For each row, touch one probe to each point.

| One probe | Other probe |
|---|---|
| PRT-10288 positive screw terminal | Left L298N motor-power screw |
| PRT-10288 positive screw terminal | Right L298N motor-power screw |
| PRT-10288 negative screw terminal | Left L298N GND screw |
| PRT-10288 negative screw terminal | Right L298N GND screw |
| PRT-10288 negative screw terminal | ESP32 GND pin |
| PRT-10288 negative screw terminal | PCA9685 GND |

**Check before continuing:**

- [ ] Two Qwiic cables join the ESP32, the Qwiic Button, and the MicroPressure sensor
- [ ] PCA9685 VCC is ESP32 3V3, SDA is GPIO 23, SCL is GPIO 22, and V+ and OE are open
- [ ] Both `5V-EN` jumpers are installed, and the ENA and ENB caps are removed on both modules
- [ ] Channel 11 is unwired, and the left OUT3/OUT4 pair is open
- [ ] The two modules' `+5 V` terminals are not connected to each other or to the ESP32
- [ ] USB is disconnected, the battery is disconnected, and the adapter is unplugged from the wall
- [ ] The meter showed continuity on each listed pair

<a id="6-connect-the-tubing"></a>
<a id="step-03-connect-tubing"></a>

## Step 03: Connect tubing

Leave USB disconnected, the battery disconnected, and the adapter unplugged from the wall.

Port names are in [Tube ports](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/RheoBoardOTS/hardware/tube-wiring/README.md). The ZR370-02PM draws air in the side port and pushes it out the tubing port. Reversing the motor wires does not flip that airflow.

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/step03-tubing.png" alt="Air tubing: PUMP1 side port to the valve metal pole, PUMP2 tubing port to the valve plastic pole, and valve common through a tee to the MicroPressure sensor and the sensing tube." width="720">

*Lines show which ports join, not where the parts sit.*

| Valve | PCA9685 channel 8 | Common connects to |
|---|---|---|
| Full-off | full-off | Metal pole (vacuum, PUMP1) |
| Full-on | full-on | Plastic pole (pressure, PUMP2) |

1. Connect each row.

| From | To |
|---|---|
| PUMP1 side port (inlet) | Valve metal pole |
| PUMP1 tubing port (outlet) | Open to atmosphere |
| PUMP2 tubing port (outlet) | Valve plastic pole |
| PUMP2 side port (inlet) | Open to atmosphere |
| Valve common | Tee |
| One tee branch | MicroPressure sensor port |
| Other tee branch | Sensing tube |

**Check before continuing:**

- [ ] USB is disconnected, the battery is disconnected, and the adapter is unplugged from the wall
- [ ] PUMP1's side port goes to the valve metal pole, and its tubing port is open
- [ ] PUMP2's tubing port goes to the valve plastic pole, and its side port is open
- [ ] Valve common goes to the tee, one branch goes to the MicroPressure sensor, and the other branch goes to the sensing tube

<a id="step-03-install-firmware"></a>
<a id="step-04-install-firmware"></a>

## Step 04: Install firmware

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/step04-firmware.png" alt="Firmware workflow: install the board package and libraries, select SparkFun ESP32 Thing Plus, upload, and confirm the startup line at 115200 baud." width="720">

*Install and startup workflow.*

Install the sketch under [Install](Firmware#install) on the Firmware page. Leave the battery disconnected. Leave the 12 V adapter unplugged from the wall.

When the [RheoBoardOTS - DIY startup check](Firmware#diy-startup-check) passes, return to [Step 05: Check power and idle behavior](#step-05-check-power-and-idle-behavior). Leave USB connected. Leave the adapter unplugged from the wall.

**Check before continuing:**

- [ ] The RheoBoardOTS - DIY startup check passed
- [ ] USB is connected
- [ ] The battery is disconnected
- [ ] The adapter is unplugged from the wall

<a id="step-04-check-startup-and-power"></a>
<a id="step-04-power-on-test"></a>
<a id="step-04-check-power-and-idle-behavior"></a>
<a id="step-05-check-power-and-idle-behavior"></a>

## Step 05: Check power and idle behavior

Start here after the Firmware startup check has passed. USB is connected. The battery stays disconnected. The adapter is unplugged from the wall.

The 12 V adapter feeds both L298N motor inputs directly, with no extra converters. The pumps are rated about 4.5 V and the valve about 6 V. This direct drive has been operated, including short REPs and continuous pumping. Whether that stays inside those ratings is still an open engineering question.

Keep the adapter unplugged until the plug-to-jack compatibility described in [Step 02](#connect-the-power-wiring) has been confirmed.

**Actions:**

1. Set the panel on a stable surface. Leave slack in the tubing, the USB cable, and the adapter cable.

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/step05-power-check.png" alt="Power check after startup: read the ratings note, plug in the adapter with no command sent, continue if nothing moves, and unplug the adapter if a pump or the valve moves." width="720">

*Idle check with no command sent.*

2. Plug the adapter into the wall. Its DC wiring stays on both L298N motor-power inputs. Leave USB connected. Leave the battery disconnected.
3. Watch the pumps and the valve with no command sent. They should stay still. If a pump or the valve moves, unplug the adapter from the wall and stop.

**Check before continuing:**

- [ ] The ALT-1202 plug fit in the PRT-10288 jack was confirmed before the adapter was plugged into the wall
- [ ] The adapter is plugged into the wall, and its output feeds both L298N motor inputs
- [ ] USB is connected and the battery is disconnected
- [ ] With no command sent, the pumps and the valve stayed still

<a id="step-05-set-up-and-run-your-first-measurement"></a>
<a id="step-05-read-pressure"></a>
<a id="step-06-read-pressure"></a>

## Step 06: Read pressure

This test uses the sketch defaults on [Firmware](Firmware#defaults). The sensing tube has no required condition for this first reading.

**You need:**

- USB connected, from Step 05
- The 12 V adapter plugged into the wall, from the powered check
- The battery disconnected
- Serial Monitor at 115200 baud

**Actions:**

1. In Serial Monitor, set the baud rate to **115200**. Set the line ending to Newline, Carriage return, or Both NL & CR. The sketch treats a newline or a carriage return as the end of a command.
2. Send this command. Sending `REP` operates the pumps.

```text
REP
```

3. Wait until the REP finishes. The monitor then prints these lines. It does not print them while the REP is still running, and a `REP` does not print `#S` lines.

| Output | Meaning |
|---|---|
| `#REP_START` | The log of that REP is starting. |
| `#PH,<ms>,<phase>` | One phase mark. `<ms>` is milliseconds since the REP started. With the factory defaults, `<phase>` is `BASELINE`, `RETRACT_VALVE`, `RETRACT_PUMP`, `EXTRUDE_VALVE`, `EXTRUDE_PUMP`, `RELAX`, or `STOP`. |
| `#REP_SAMPLES,<count>` | How many 18 ms pressure samples were stored. `<count>` is a number. |
| `#REP_END` | The log of that REP is done. |

Pressure samples for that REP go out over BLE as `/rheo/sense/air`. They are not printed on USB.

4. After `#REP_END`, unplug the adapter from the wall, then disconnect USB. A finished REP leaves the valve full-on until the sketch releases it. Unplugging the adapter removes coil power.

Treat this as a first reading of the REP log. It is not a calibration, and it is not a validated material measurement.

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/step06-pressure-output.png" alt="Symbolic serial-output figure kept with the pressure step. The lines this sketch prints after REP are in the table above." width="720">

*Symbolic figure. The lines this sketch prints after `REP` are in the table above.*

If `#REP_START` is missing, no `#PH` line appears, `#REP_SAMPLES` has no number, or `#REP_END` does not appear, unplug the adapter from the wall, then disconnect USB, before any physical check. Then use the [RheoBoardOTS - DIY startup check](Firmware#diy-startup-check).

**Check:**

- [ ] The monitor showed `#REP_START`, one or more `#PH,<ms>,<phase>` lines, `#REP_SAMPLES,<count>`, and `#REP_END`
- [ ] `<count>` was a number
- [ ] After the reading, the adapter is unplugged from the wall and USB is disconnected
- [ ] The battery is disconnected

**Next:** [Maintenance](Maintenance).
