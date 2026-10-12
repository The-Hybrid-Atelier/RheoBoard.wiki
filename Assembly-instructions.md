This page is the RheoBoardOTS - DIY assembly guide for the flat 3D-printed panel. It ends when the hardware is assembled, the firmware has started, and USB Serial Monitor shows a first pressure reading.

Two air pumps and one valve run a REP ([What is REP?](What-is-REP)). An ESP32 drives them, and a Qwiic MicroPressure sensor reads the pressure. Solder only when a board has no headers, or an actuator lead is not fitted. Use Arduino IDE 2.x.

<img src="https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/main/BuildYourOwn/images/teaser.jpg" alt="Assembled RheoBoardOTS bench prototype" width="480">

## Contents

1. [Assemble the platform](#step-01-assemble-the-platform)
2. [Connect electronics and tubing](#step-02-connect-electronics-and-tubing)
3. [Install firmware](#step-03-install-firmware)
4. [Check startup and power](#step-04-check-startup-and-power)
5. [Read pressure](#step-05-read-pressure)

## Before you start

- Purchased parts are on [Parts to buy](Parts-to-buy). Printed parts are on [Parts to 3D print](Parts-to-3D-print).
- Design files: [`encloser`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/BuildYourOwn/cad/encloser), [`connector`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/BuildYourOwn/cad/connector), [`electronic-wiring`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/BuildYourOwn/hardware/electronic-wiring), and [`tube-wiring`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/BuildYourOwn/hardware/tube-wiring).
- Tools are on [Assembly tools](Assembly-tools).
- Read [Safety](Safety) before you connect the adapter or USB.

## Power

USB powers the ESP32. The 12 V adapter does not power the ESP32. These steps leave the battery disconnected.

The adapter on [Parts to buy](Parts-to-buy) is the Cysljoyful ALT-1202. Its output is 12 V DC at 2 A. Step 02 connects that output to both L298N motor-power inputs. Leave it unplugged from the wall until the powered check in [Step 04](#step-04-check-startup-and-power).

## Step 01: Assemble the platform

**You need:**

- PLA and a 3D printer, for the panel parts
- A slicer that opens STEP files, and a slicer or mesh viewer for the sensing-tube STL
- [`base_panel.STEP`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/cad/encloser/part/base_panel.STEP)
- [`pump_holder.STEP`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/cad/encloser/part/pump_holder.STEP)
- [`valve_bracket.STEP`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/cad/encloser/part/valve_bracket.STEP)
- [`sensing_tube.stl`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/cad/connector/sensing_tube.stl)
- PUMP1 and PUMP2 (Adafruit 4699), the valve (Adafruit 4663), the Qwiic MicroPressure sensor, the ESP32 Thing Plus, the Qwiic Button, the Adafruit ATtiny1616 seesaw breakout (PID 5690), and two L298N modules
- Zip ties
- Adafruit 4661 silicone tubing (1 m, 3 mm ID, 5 mm OD, for air only)

Print `base_panel.STEP`, `pump_holder.STEP`, and `valve_bracket.STEP` in PLA. Those panel files were set up on a Bambu Lab printer with that printer's normal profile. Orientation, supports, copy count, and the sensing-tube material are still open. STL dimensions are in millimetres. `connector_small.stl` and the FTLLB220-6005 fitting are optional and are not required for these steps.

**Actions:**

1. Print the three panel parts in PLA and prepare `sensing_tube.stl`.
2. Place the seesaw, PUMP1, PUMP2, L298N #1, and L298N #2 on the panel. PUMP1 is the vacuum pump. PUMP2 is the pressure pump. L298N #1 drives the two pumps. L298N #2 drives the valve.
3. Secure the parts with zip ties. Leave a clear path for the cables and the tubing.

> **Photo to add:** Panel layout. Show the seesaw, PUMP1, PUMP2, L298N #1, L298N #2, and the mounting positions.

**Check before continuing:**

- [ ] The panel parts are printed in PLA, and the sensing tube is prepared
- [ ] The seesaw, both pumps, and both drivers are secured with zip ties and identifiable
- [ ] Cables and tubing have an open path on the panel

## Step 02: Connect electronics and tubing

**You need:**

- 3 Qwiic cables
- Hookup wire
- The 12 V adapter, unplugged from the wall
- Adafruit 4661 tubing, a tee, and the sensing tube from Step 01
- Flush cutters, wire strippers, a small screwdriver, and a multimeter
- A soldering iron and solder only if a header or a wire lead is not fitted

Keep USB disconnected, the battery disconnected, and the adapter unplugged from the wall while you wire.

<img src="https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/main/BuildYourOwn/hardware/electronic-wiring/wiring-diagram.png" alt="Electrical wiring diagram for the ESP32, seesaw, two L298N modules, pumps, and valve" width="576">

[Open the full-size diagram](https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/main/BuildYourOwn/hardware/electronic-wiring/wiring-diagram.png)

### 1. Connect the Qwiic boards

Four boards share one chain: the ESP32 Thing Plus, the Qwiic Button, the MicroPressure sensor, and the ATtiny1616 seesaw. Three Qwiic cables join them. Qwiic supplies 3.3 V and ground to the seesaw.

1. Connect the four boards with three Qwiic cables. The order of the button, the sensor, and the seesaw does not matter.
2. Leave the seesaw `Vin` pin open.

| Board | I2C address |
|---|---|
| SparkFun ESP32 Thing Plus | Qwiic host |
| SparkFun Qwiic Button | `0x6F` |
| SparkFun Qwiic MicroPressure | `0x18` |
| Adafruit ATtiny1616 seesaw | `0x49` |

> **Photo to add:** Qwiic chain. Show the four boards and the three cables.

### 2. Set the driver jumpers

Set the jumper caps before you connect the signal wires.

1. Set each cap to this table.

| Jumper | L298N #1 | L298N #2 |
|---|---|---|
| `5V-EN` | Installed | Installed |
| ENA jumper cap | Removed | Removed |
| ENB jumper cap | Removed | Removed |

The `5V-EN` cap is the jumper. The `+5 V` terminal is that module's regulator output.

> **Photo to add:** L298N jumper positions. Label 5V-EN as installed and the ENA/ENB caps as removed.

### 3. Connect the control and load wires

1. Connect each seesaw signal.

| From | To | Controls |
|---|---|---|
| Pin 0 | L298N #1 ENA | PUMP1 vacuum |
| Pin 1 | L298N #1 ENB | PUMP2 pressure |
| Pin 5 | L298N #2 ENB | Valve |

2. Leave seesaw pin 4 open.
3. Connect the logic and load wires. Leave each `+5 V` terminal on its own module. With `5V-EN` installed, leave that terminal off any other 5 V source.

| From | To |
|---|---|
| L298N #1 IN1 | This module's `+5 V` terminal |
| L298N #1 IN2 | This module's GND |
| L298N #1 OUT1 and OUT2 | PUMP1 leads |
| L298N #1 IN3 | This module's `+5 V` terminal |
| L298N #1 IN4 | This module's GND |
| L298N #1 OUT3 and OUT4 | PUMP2 leads |
| L298N #2 ENA, IN1, IN2, OUT1, and OUT2 | Open |
| L298N #2 IN3 | This module's `+5 V` terminal |
| L298N #2 IN4 | This module's GND |
| L298N #2 OUT3 and OUT4 | Valve leads |

### 4. Connect the power wiring

The adapter plug is center-positive, 5.5 mm outside and 2.5 mm inside. Positive is the center contact. Negative is the outer sleeve.

1. Leave USB disconnected, the battery disconnected, and the adapter unplugged from the wall.
2. Connect each row. The negative row is the common ground: adapter negative, both L298N GND screws, and the ESP32 GND pin, tied together.

| From | To |
|---|---|
| Adapter positive (center contact) | L298N #1 motor-power screw and L298N #2 motor-power screw |
| Adapter negative (barrel sleeve) | L298N #1 GND, L298N #2 GND, and the ESP32 GND pin |

### 5. Check the wiring

Check continuity with the circuit unpowered. [Remove power before this measurement](https://www.fluke.com/en-us/learn/blog/digital-multimeters/how-to-measure-resistance). Continuity means those two points are connected, and no continuity on that pair means the conductor does not reach the screw. A beep between the positive conductor and a ground screw is outside this check: the L298N circuitry can affect it, and there is no ohm threshold.

1. Unplug the adapter from the wall. Disconnect USB. Leave the battery disconnected.
2. Leave the adapter's DC conductors connected to the screws. On the barrel plug, the center contact is positive and the outer sleeve is negative. Separate that plug from the driver wiring only when the wires that remain on the screws are the conductors you will probe.
3. Set the meter to continuity.
4. Probe each row.

| Points | Result |
|---|---|
| Adapter positive conductor and the L298N #1 motor-power screw | Continuity. 12 V positive reaches that screw. |
| Adapter positive conductor and the L298N #2 motor-power screw | Continuity. 12 V positive reaches that screw. |
| Adapter negative conductor and the L298N #1 GND screw | Continuity. This ground is on the common ground. |
| Adapter negative conductor and the L298N #2 GND screw | Continuity. This ground is on the common ground. |
| Adapter negative conductor and the ESP32 GND pin | Continuity. This ground is on the common ground. |

### 6. Connect the tubing

Port names are in [Tube ports](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/hardware/tube-wiring/README.md). The ZR370-02PM draws air in the side port and pushes it out the tubing port. Reversing the motor wires does not flip that airflow.

<img src="https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/main/BuildYourOwn/hardware/tube-wiring/tube-connection.png" alt="Pneumatic diagram of PUMP1, PUMP2, the valve, the tee, and the MicroPressure sensor" width="512">

[Open the full-size diagram](https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/main/BuildYourOwn/hardware/tube-wiring/tube-connection.png)

| Valve | Seesaw pin 5 | Common connects to |
|---|---|---|
| Off | Low | Metal pole (PUMP1, vacuum) |
| On | High | Plastic pole (PUMP2, pressure) |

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

> **Photo to add:** Tubing. Show the pump ports, valve common, the tee, the sensor branch, and the sensing-tube branch.

**Check before continuing:**

- [ ] Three Qwiic cables join the four boards, and seesaw `Vin` is open
- [ ] Both `5V-EN` jumpers are installed, and the ENA and ENB caps are removed on both modules
- [ ] Seesaw pin 4 is open, and L298N #2 ENA, IN1, IN2, OUT1, and OUT2 are open
- [ ] The two `+5 V` terminals are on their own modules
- [ ] USB is disconnected, the battery is disconnected, and the adapter is unplugged from the wall
- [ ] The meter shows continuity from the adapter positive conductor to both motor-power screws
- [ ] The meter shows continuity from the adapter negative conductor to both L298N GND screws and the ESP32 GND pin
- [ ] PUMP1's side port goes to the valve metal pole, and its tubing port is open
- [ ] PUMP2's tubing port goes to the valve plastic pole, and its side port is open
- [ ] Valve common goes to the tee, one branch goes to the MicroPressure sensor, and the other branch goes to the sensing tube

## Step 03: Install firmware

The sketch folder is [`2P1V_Adafruit`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/code/firmware/2P1V_Adafruit). Other commands and the defaults are on [Firmware](Firmware).

**You need:**

- A data-capable micro-USB cable
- A computer
- Arduino IDE 2.x
- git

**Actions:**

1. Leave the battery disconnected and the adapter unplugged from the wall.
2. Download the repository.

```bash
git clone https://github.com/The-Hybrid-Atelier/RheoBoard.git
```

3. Open `RheoBoard/code/firmware/2P1V_Adafruit/`. It holds `2P1V_Adafruit.ino`, `PneumaticSystem.h`, `PneumaticSystem.cpp`, `RheoSystem.h`, and `RheoSystem.cpp`. In Arduino IDE, open `2P1V_Adafruit.ino`. Leave the folder name as `2P1V_Adafruit`.
4. Open Settings (macOS) or Preferences (Windows and Linux). Paste this URL into Additional boards manager URLs.

```text
https://espressif.github.io/arduino-esp32/package_esp32_index.json
```

5. Open Boards Manager. Install the `esp32` package by Espressif Systems.
6. Install these libraries from Library Manager.

| Library | Where |
|---|---|
| SparkFun Qwiic Button | Library Manager |
| SparkFun MicroPressure | Library Manager |
| Adafruit seesaw Library | Library Manager |
| OSC by Adrian Freed | Library Manager |

7. Clone ThingPlusBLEOSC into the `libraries` folder of your sketchbook. The sketchbook location is in that same Settings or Preferences window. On macOS, the usual location, if you have not moved the sketchbook, is `~/Documents/Arduino`.

```bash
cd ~/Documents/Arduino/libraries
git clone https://github.com/cearto/ThingPlusBLEOSC.git
```

If Settings or Preferences shows a different sketchbook location, clone into the `libraries` folder there.

8. Quit Arduino IDE and open it again.
9. Connect the micro-USB cable to the ESP32 and the computer.
10. Select the board **SparkFun ESP32 Thing Plus**. Select the port for that cable.
11. Upload.
12. Open Serial Monitor. Set the baud rate to **115200**.
13. Find this line.

```text
2P1V_Adafruit initialized. Send rheo/api for supported commands.
```

When the Qwiic Button is found, the monitor also prints:

```text
Qwiic button ready (1-click=REP, 2-click=suck, hold=blow).
```

| Message | Next action |
|---|---|
| `Qwiic button not found (required for documented button controls; continuing without it).` | Recheck the Qwiic Button. The sketch continues. Unplug the adapter from the wall, disconnect USB, and leave the battery disconnected before you change a wire. |
| `PneumaticSystem: ATtiny1616 seesaw board not found on Qwiic bus.` | Stop. Unplug the adapter from the wall, disconnect USB, and leave the battery disconnected. Recheck the seesaw on the Qwiic chain. |
| `PneumaticSystem: MPRLS pressure sensor not found on Qwiic bus.` | Stop. Unplug the adapter from the wall, disconnect USB, and leave the battery disconnected. Recheck the MicroPressure sensor on the Qwiic chain. |
| `PneumaticSystem: HAL init failed (seesaw board and/or MPRLS not found).` | Stop. The sketch does not continue. Unplug the adapter from the wall, disconnect USB, and leave the battery disconnected, then recheck the Qwiic chain. |

14. Leave USB connected. Leave the battery disconnected. Leave the adapter unplugged from the wall.

> **Photo to add:** Arduino setup. Show the selected board, the selected port, and the startup output.

**Check before continuing:**

- [ ] The open folder is named `2P1V_Adafruit` and contains the `.ino`, `.h`, and `.cpp` files
- [ ] USB was connected before its port was selected
- [ ] The board is SparkFun ESP32 Thing Plus
- [ ] Serial Monitor baud is 115200
- [ ] The monitor shows `2P1V_Adafruit initialized. Send rheo/api for supported commands.`
- [ ] The monitor does not show `PneumaticSystem: HAL init failed (seesaw board and/or MPRLS not found).`
- [ ] USB is connected, the battery is disconnected, and the adapter is unplugged from the wall

## Step 04: Check startup and power

<a id="step-04-power-on-test"></a>

**You need:**

- The micro-USB cable, connected
- Serial Monitor at 115200 baud
- The 12 V adapter, unplugged from the wall until the powered check in this step

### Controller-only startup

1. Set the panel on a stable surface. Leave slack in the tubing, the USB cable, and the adapter cable.
2. Leave the battery disconnected. Leave the adapter unplugged from the wall. Leave USB connected.
3. Open Serial Monitor at **115200**. Confirm that Step 03 showed the startup line while the adapter was unplugged from the wall. If that line never appeared, use the message table in Step 03. Unplug the adapter from the wall, disconnect USB, and leave the battery disconnected before you change a wire.

At startup the sketch turns both pumps off and sets the valve output low. With the adapter unplugged from the wall, the pumps have no motor power.

### Powered actuator check

4. Read this before you plug the adapter into the wall.

The 12 V adapter feeds both L298N motor inputs directly, with no extra converters. The pumps are rated about 4.5 V and the valve about 6 V. This direct drive has been operated, including short REPs and continuous pumping. Whether that stays inside those ratings is still an open engineering question.

5. Plug the adapter into the wall. Its DC wiring stays on both L298N motor-power inputs. Leave USB connected. Leave the battery disconnected.
6. Watch the pumps and the valve with no command sent. They should stay still. If a pump or the valve moves, unplug the adapter from the wall and stop.

**Check before continuing:**

- [ ] The startup line was read with USB connected and the adapter unplugged from the wall
- [ ] The adapter is now plugged into the wall, and its output feeds both L298N motor inputs
- [ ] The battery is disconnected
- [ ] With no command sent, the pumps and the valve stayed still

## Step 05: Read pressure

<a id="step-05-set-up-and-run-your-first-measurement"></a>

Use the defaults on [Firmware](Firmware#defaults) for this test. Those runtime settings reset when power is removed.

**You need:**

- USB connected, from Step 04
- The 12 V adapter plugged into the wall, from the powered check
- Serial Monitor at 115200 baud

**Actions:**

1. Leave USB connected and leave the adapter plugged into the wall. Leave the battery disconnected.
2. In Serial Monitor, set the baud rate to **115200**. Set the line ending to Newline, Carriage return, or Both NL & CR. The sketch treats a newline or a carriage return as the end of a command.
3. Send this command. Sending `REP` operates the pumps.

```text
REP
```

4. Read the monitor while the REP runs. The sketch prints a line that begins with `#REP_START,` and then a pressure reading. During the REP it prints `#S,<ms>,<Pa>`. The last field is pressure in pascals. It also prints `#PH,<ms>,<phase>` as the phase changes. When the REP ends, it prints `#REP_END`. The sketch does not print `#S` lines while it is idle.
5. Treat this as a first pressure reading. It is not a calibration, and it is not a validated material measurement.

> **Photo to add:** First reading. Show real Serial Monitor pressure records from a REP, including the start and end lines.

RheoData is separate working software. This reading does not require it.

> **Guide to add:** RheoData setup.

**Check:**

- [ ] USB is connected and the adapter is plugged into the wall
- [ ] The battery is disconnected
- [ ] Serial Monitor is set to 115200, with the line ending Newline, Carriage return, or Both NL & CR
- [ ] `REP` was sent, and the pumps ran
- [ ] The monitor showed a `#REP_START` line, `#S,<ms>,<Pa>` lines during the REP, and `#REP_END`
- [ ] The last field of each `#S` line was read as pressure in pascals

## Later: GL45 probe

The GL45 probe is still being designed. Its files are not available. These steps do not use it, and they do not include a sample-measurement procedure.

**Next:** [Maintenance](Maintenance).
