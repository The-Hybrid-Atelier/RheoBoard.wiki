This page is the RheoBoardOTS - DIY assembly guide for the flat 3D-printed panel. Two air pumps and one valve run a REP (retraction-extrusion pulse). An ESP32 drives them. A Qwiic MicroPressure sensor streams the pressure trace.

Solder only when a board has no headers, or an actuator lead is not fitted. Use Arduino IDE 2.x.

<img src="https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/main/BuildYourOwn/images/teaser.jpg" alt="Assembled RheoBoardOTS bench prototype" width="480">

## Contents

1. [Assemble the platform](#step-01-assemble-the-platform)
2. [Connect electronics and tubing](#step-02-connect-electronics-and-tubing)
3. [Install firmware](#step-03-install-firmware)
4. [Power-on test](#step-04-power-on-test)
5. [Set up and run your first measurement](#step-05-set-up-and-run-your-first-measurement)

## Before you start

- Purchased parts are on [Parts to buy](Parts-to-buy). Printed parts are on [Parts to 3D print](Parts-to-3D-print).
- Design files: [`encloser`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/BuildYourOwn/cad/encloser), [`connector`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/BuildYourOwn/cad/connector), [`electronic-wiring`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/BuildYourOwn/hardware/electronic-wiring), and [`tube-wiring`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/BuildYourOwn/hardware/tube-wiring).
- Tools are on [Assembly tools](Assembly-tools).
- Read [Safety](Safety) before you connect the adapter or USB.

## Power

The pumps and the valve use the 12 V adapter. The ESP32 uses USB.

The adapter on [Parts to buy](Parts-to-buy) is the Cysljoyful ALT-1202. Its output is 12 V DC at 2 A. Its positive conductor goes to the motor-power screw on L298N #1 and the motor-power screw on L298N #2. The adapter does not power the ESP32.

These steps do not connect a battery. Leave the USB cable connected when you use the ESP32.

The adapter negative, both L298N GND terminals, and the ESP32 GND pin are connected together. That connection is the common ground. Pump and valve current stays off the ESP32.

The pumps (Adafruit 4699, ZR370-02PM) are rated about 4.5 V. The valve (Adafruit 4663) is rated 6 V. This hookup does not regulate the L298N outputs to those ratings. Each L298N `+5 V` terminal is that module's regulator output. The `5V-EN` jumper is a separate cap. Motor power is the 12 V screw.

The valve output is on or off. The steps that run the pumps are not ready. See [Step 04](#step-04-power-on-test).

## Step 01: Assemble the platform

**You need:**

- PLA, a 3D printer, and a slicer that opens STEP files
- A slicer or mesh viewer for the STL files
- [`base_panel.STEP`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/cad/encloser/part/base_panel.STEP)
- [`pump_holder.STEP`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/cad/encloser/part/pump_holder.STEP)
- [`valve_bracket.STEP`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/cad/encloser/part/valve_bracket.STEP)
- [`sensing_tube.stl`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/cad/connector/sensing_tube.stl)
- [`connector_small.stl`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/cad/connector/connector_small.stl)
- PUMP1 and PUMP2 (Adafruit 4699), the valve (Adafruit 4663), the Qwiic MicroPressure sensor, the ESP32 Thing Plus, the Qwiic Button, the Adafruit ATtiny1616 seesaw breakout (PID 5690), and two L298N modules
- Value Plastics FTLLB220-6005 fitting
- Adafruit 4661 silicone tubing (1 m, 3 mm ID, 5 mm OD, for air only), for the sensing-tube fit
- Purchasing stays on [Parts to buy](Parts-to-buy)

**Actions:**

1. Print [`base_panel.STEP`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/cad/encloser/part/base_panel.STEP), [`pump_holder.STEP`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/cad/encloser/part/pump_holder.STEP), and [`valve_bracket.STEP`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/cad/encloser/part/valve_bracket.STEP) in PLA. The panel folder names a Bambu Lab printer and that printer's normal profile as the setup used for these files. Use that profile on a Bambu Lab printer. Another printer needs its own settings, and those settings are not in this guide. Print orientation, supports, and how many copies of each file are not in this guide yet.
2. Print [`sensing_tube.stl`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/cad/connector/sensing_tube.stl) and [`connector_small.stl`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/cad/connector/connector_small.stl). Import them at 100% scale. Dimensions are in millimetres. Use the tube for sensing. The sensing-tube material is not stated.
3. Seat the sensing-tube thread. Seat the luer on the FTLLB220-6005 fitting. Seat the tubing on that fitting. This checks that the parts sit together. A pressure leak test is not in this guide yet.

The first mechanical assembly can continue without a GL45 cap. A sample measurement that uses the GL45 probe needs a two-port cap and a tube to that cap. Those files are not in the repository yet. `sensing_tube.stl` and `connector_small.stl` are not those parts.

4. Place the parts on the panel. PUMP1 is the vacuum pump: its side port is the inlet, and its tubing port is the outlet, open to atmosphere. PUMP2 is the pressure pump. L298N #1 drives PUMP1 and PUMP2. L298N #2 drives the valve. The seesaw breakout is the Adafruit ATtiny1616 board. Step 02 wires it.

<img src="img/panel/panel-annotated.jpg" width="480" alt="Photo of the 3D-printed panel with pumps, valve, sensor, ESP32, button, and two L298N boards">

This photo does not identify PUMP1 versus PUMP2 or L298N #1 versus L298N #2, and it does not show the seesaw breakout. Mounting positions for those parts are not labeled yet. A fastener for the panel's 4 mm holes is not named yet.

5. Leave a clear path for the cables and the tubing.

**Check before continuing:**

- [ ] `base_panel.STEP`, `pump_holder.STEP`, and `valve_bracket.STEP` are printed in PLA
- [ ] `sensing_tube.stl` and `connector_small.stl` are printed
- [ ] The sensing-tube thread is seated
- [ ] The luer is seated on the FTLLB220-6005 fitting
- [ ] The tubing is seated on that fitting
- [ ] You can point to PUMP1, PUMP2, L298N #1, L298N #2, and the seesaw breakout
- [ ] Cables and tubing have an open path on the panel

## Step 02: Connect electronics and tubing

**You need:**

- 3 Qwiic cables
- Hookup wire
- The 12 V adapter, unplugged
- Adafruit 4661 tubing
- A tee
- The sensing tube, small connector, and FTLLB220-6005 fitting from Step 01
- Flush cutters, wire strippers, a small screwdriver, and a multimeter
- A soldering iron and solder only if a header or a wire lead is not fitted

Keep USB disconnected, the battery disconnected, and the 12 V adapter unplugged while you wire.

<img src="https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/main/BuildYourOwn/hardware/electronic-wiring/wiring-diagram.png" alt="Electrical wiring diagram for the ESP32, seesaw, two L298N modules, pumps, and valve" width="576">

[Open the full-size diagram](https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/main/BuildYourOwn/hardware/electronic-wiring/wiring-diagram.png)

### 1. Connect the Qwiic boards

Four boards share one chain: the ESP32 Thing Plus, the Qwiic Button, the MicroPressure sensor, and the ATtiny1616 seesaw. Three Qwiic cables join them. Qwiic supplies 3.3 V and ground to the seesaw.

1. Connect the four boards with three Qwiic cables.
2. Leave the seesaw `Vin` header unconnected.

| Board | I2C address |
|---|---|
| SparkFun ESP32 Thing Plus | Qwiic host |
| SparkFun Qwiic Button | `0x6F` |
| SparkFun Qwiic MicroPressure | `0x18` |
| Adafruit ATtiny1616 seesaw | `0x49` |

The order of the button, the sensor, and the seesaw does not matter.

### 2. Set the driver jumpers

Set the jumper caps before you connect the signal wires.

1. Set each cap to this table.

| Jumper | L298N #1 | L298N #2 |
|---|---|---|
| `5V-EN` | Installed | Installed |
| ENA jumper cap | Removed | Removed |
| ENB jumper cap | Removed | Removed |

The `5V-EN` cap is the jumper. The `+5 V` terminal is the module's regulator output. They are not the same point.

### 3. Connect the control and load wires

Seesaw pins 0 and 1 are pump enable signals. Seesaw pin 5 is the valve enable signal.

1. Connect each row.

| From the seesaw board | To the driver | Controls |
|---|---|---|
| Pin 0 | L298N #1 ENA | Vacuum pump (PUMP1) |
| Pin 1 | L298N #1 ENB | Pressure pump (PUMP2) |
| Pin 5 | L298N #2 ENB | Valve |

2. Leave seesaw pin 4 unconnected.
3. Connect the logic and load wires.

| From | To |
|---|---|
| L298N #1 IN1 | This module's `+5 V` terminal |
| L298N #1 IN2 | This module's GND |
| L298N #1 OUT1 and OUT2 | PUMP1 leads |
| L298N #1 IN3 | This module's `+5 V` terminal |
| L298N #1 IN4 | This module's GND |
| L298N #1 OUT3 and OUT4 | PUMP2 leads |
| L298N #2 ENA, IN1, IN2, OUT1, and OUT2 | Not connected |
| L298N #2 IN3 | This module's `+5 V` terminal |
| L298N #2 IN4 | This module's GND |
| L298N #2 OUT3 and OUT4 | Valve leads |

Wire type and gauge are not specified yet. Keep each module's `+5 V` terminal on that module. Do not tie the two `+5 V` terminals together. Do not connect another 5 V supply to a `+5 V` terminal while that module's `5V-EN` jumper is installed.

### 4. Connect the power wiring

The adapter plug is center-positive, 5.5 mm outside and 2.5 mm inside. A jack or pigtail that mates this plug to the L298N screws is not specified yet.

1. Leave USB disconnected, the battery disconnected, and the 12 V adapter unplugged.
2. Connect the positive wire to both motor-power screws. Connect the negative wire to the common ground.

| From | To |
|---|---|
| Adapter positive (center contact) | L298N #1 motor-power screw and L298N #2 motor-power screw |
| Adapter negative (barrel sleeve) | L298N #1 GND, L298N #2 GND, and the ESP32 GND pin |

### 5. Check the wiring

Measure resistance with the circuit unpowered. [Remove power before a resistance measurement](https://www.fluke.com/en-us/learn/blog/digital-multimeters/how-to-measure-resistance). This guide does not give an ohm value.

1. Disconnect USB, the battery, and the 12 V adapter. Unplug the adapter from the wall.
2. Set the meter to continuity or resistance.
3. Probe each row.

| Points | Result |
|---|---|
| Adapter positive conductor and the L298N #1 motor-power screw | Continuity |
| Adapter positive conductor and the L298N #2 motor-power screw | Continuity |
| Adapter negative conductor and the L298N #1 GND screw | Continuity |
| Adapter negative conductor and the L298N #2 GND screw | Continuity |
| Adapter negative conductor and the ESP32 GND pin | Continuity |
| Adapter positive conductor and the ESP32 GND pin | No continuity |
| Adapter positive conductor and either L298N GND screw | No continuity |

A resistance check to the ESP32 VUSB pin is not specified yet. The wiring diagram does not identify that pin.

### 6. Connect the tubing

The valve selects the pole. Port names are in [Tube ports](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/hardware/tube-wiring/README.md).

<img src="https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/main/BuildYourOwn/hardware/tube-wiring/tube-connection.png" alt="Pneumatic tube diagram. The firmware sequence is baseline, retract, extrude, then relax." width="512">

[Open the full-size diagram](https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/main/BuildYourOwn/hardware/tube-wiring/tube-connection.png)

The firmware sequence is baseline, retract, extrude, then relax. The diagram footer says "No baseline."

| Valve | Seesaw pin 5 | Common connects to |
|---|---|---|
| Off | Low | Metal pole (PUMP1, vacuum) |
| On | High | Plastic pole (PUMP2, pressure) |

1. Connect the four pump-port rows. The valve common, the sensor, and the chamber or nozzle are not specified yet.

| From | To |
|---|---|
| PUMP1 side port (inlet) | Valve metal pole |
| PUMP1 tubing port (outlet) | Open to atmosphere |
| PUMP2 tubing port (outlet) | Valve plastic pole |
| PUMP2 side port (inlet) | Open to atmosphere |
| Valve common | A tee. The tee part is not specified yet. |
| MicroPressure sensor port | That tee |
| Chamber or nozzle | The remaining branch of that tee. This end is not specified yet. |

Reversing the motor wires does not flip airflow. The ZR370-02PM draws air in the side port and pushes it out the tubing port. The length of each tube run is not stated.

**Check before continuing:**

- [ ] Three Qwiic cables join the four boards
- [ ] Seesaw pin 4 has no wire
- [ ] Seesaw `Vin` has no wire
- [ ] Both `5V-EN` jumpers are installed
- [ ] The ENA and ENB jumper caps are removed on both modules
- [ ] L298N #2 ENA, IN1, IN2, OUT1, and OUT2 have no wires
- [ ] The two `+5 V` terminals are not tied together
- [ ] USB, the battery, and the 12 V adapter are disconnected
- [ ] The meter shows continuity from the adapter positive conductor to both motor-power screws
- [ ] The meter shows continuity from the adapter negative conductor to both L298N GND screws and the ESP32 GND pin
- [ ] The meter shows no continuity from the adapter positive conductor to the ESP32 GND pin or to either L298N GND screw
- [ ] PUMP1's side port goes to the valve metal pole, and its tubing port is open
- [ ] PUMP2's tubing port goes to the valve plastic pole, and its side port is open

## Step 03: Install firmware

The sketch folder is [`2P1V_Adafruit`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/code/firmware/2P1V_Adafruit). Button, triad, and tuning commands are on [Firmware](Firmware).

**You need:**

- A data-capable micro-USB cable
- A computer
- Arduino IDE 2.x
- git

**Actions:**

1. Leave the battery disconnected and the 12 V adapter unplugged.
2. Download the repository.

```bash
git clone https://github.com/The-Hybrid-Atelier/RheoBoard.git
```

3. Open the folder `RheoBoard/code/firmware/2P1V_Adafruit/`. It holds `2P1V_Adafruit.ino`, `PneumaticSystem.h`, `PneumaticSystem.cpp`, `RheoSystem.h`, and `RheoSystem.cpp`. In Arduino IDE, open `2P1V_Adafruit.ino`. Leave the folder name as `2P1V_Adafruit`.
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
9. Select the board **SparkFun ESP32 Thing Plus**. Select the port for the micro-USB cable.
10. Connect USB. Upload.
11. Open Serial Monitor. Set the baud rate to **115200**.
12. Find this line.

```text
2P1V_Adafruit initialized. Send rheo/api for supported commands.
```

When the Qwiic Button is found, the monitor also prints:

```text
Qwiic button ready (1-click=REP, 2-click=suck, hold=blow).
```

| Message | Next action |
|---|---|
| `Qwiic button not found (required for documented button controls; continuing without it).` | Recheck the Qwiic Button. The sketch continues. Disconnect USB, the battery, and the 12 V adapter before you change a wire. |
| `PneumaticSystem: ATtiny1616 seesaw board not found on Qwiic bus.` | Stop. Disconnect USB, the battery, and the 12 V adapter. Recheck the seesaw board on the Qwiic chain. |
| `PneumaticSystem: MPRLS pressure sensor not found on Qwiic bus.` | Stop. Disconnect USB, the battery, and the 12 V adapter. Recheck the MicroPressure sensor on the Qwiic chain. |
| `PneumaticSystem: HAL init failed (seesaw board and/or MPRLS not found).` | Stop. The sketch does not continue. Disconnect USB, the battery, and the 12 V adapter, then recheck the Qwiic chain. |

13. Leave USB connected. Leave the battery disconnected. Leave the 12 V adapter unplugged.

**Check before continuing:**

- [ ] The open folder is named `2P1V_Adafruit` and contains the `.ino`, `.h`, and `.cpp` files
- [ ] The board is SparkFun ESP32 Thing Plus
- [ ] Serial Monitor baud is 115200
- [ ] The monitor shows `2P1V_Adafruit initialized. Send rheo/api for supported commands.`
- [ ] The monitor does not show `PneumaticSystem: HAL init failed (seesaw board and/or MPRLS not found).`
- [ ] USB is connected, the battery is disconnected, and the 12 V adapter is unplugged

## Step 04: Power-on test

**You need:**

- The micro-USB cable, connected
- Serial Monitor at 115200 baud
- The 12 V adapter, unplugged

**Actions:**

1. Set the panel on a stable surface. Leave slack in the tubing and in the USB cable and the adapter cable.
2. Leave the battery disconnected. Leave the 12 V adapter unplugged. Leave USB connected.
3. Open Serial Monitor at **115200** if it is closed.
4. Find `2P1V_Adafruit initialized. Send rheo/api for supported commands.` If that line is missing, use the message table in Step 03. Disconnect USB, the battery, and the 12 V adapter before you change a wire.

At startup the sketch turns both pumps off and sets the valve output low. With the adapter unplugged, the pumps have no motor power.

### Powered pump and valve test

This 12 V hookup does not regulate the outputs to the 4.5 V pump rating or the 6 V valve rating. The supply and drive arrangement is not confirmed. Do not plug in the 12 V adapter. Do not send `REP`. Sending `REP` runs the pumps. The powered pump and valve procedure is not ready.

If a pump or the valve moves while it should be idle, unplug the 12 V adapter. A heat check method is not in this guide.

When that arrangement is confirmed, set the Serial Monitor line ending to Newline, Carriage return, or Both NL & CR. The sketch treats a newline or a carriage return as the end of a command.

```text
REP
```

During a REP the monitor prints `#S,<ms>,<Pa>`. The last value is pressure in pascals. Those lines show data output. They do not show that the sensor is calibrated. They do not show that the tubing is assembled correctly. The sketch does not print pressure while it is idle.

**Check before continuing:**

- [ ] USB is connected
- [ ] The battery is disconnected
- [ ] The 12 V adapter is unplugged
- [ ] Serial Monitor baud is 115200
- [ ] The monitor shows `2P1V_Adafruit initialized. Send rheo/api for supported commands.`
- [ ] The monitor does not show `PneumaticSystem: HAL init failed (seesaw board and/or MPRLS not found).`
- [ ] `REP` was not sent

## Step 05: Set up and run your first measurement

Serial `REP` is the first test. Defaults and the other commands are on [Firmware](Firmware#after-the-first-measurement).

**You need:**

- Serial Monitor from Step 04
- A sample container from [Parts to buy](Parts-to-buy), after the powered test is confirmed

**Actions:**

1. Leave the 12 V adapter unplugged until the supply arrangement in Step 04 is confirmed.
2. Write down any setting line the monitor prints, such as `/rheo/rep/pull/power=54`. Those values reset when power is removed. `/db/save` is sent when a REP recording ends. It does not save settings.
3. After the arrangement is confirmed, run REPs with no sample. Then run a REP with the sample. Use the line ending from Step 04. Sending `REP` runs the pumps.

```text
REP
```

4. Read `#S,<ms>,<Pa>` while the REP runs. The last value is pascals. The lines do not prove calibration, and they do not prove that the tubing is assembled correctly.
5. Use Serial Monitor for this test. The [Software](Software) page does not yet include a RheoData download or the screen steps, so this guide does not save a trace.
6. A fixture position for the chamber or nozzle is not specified yet. The GL45 probe files named in Step 01 are still not in the repository.

**Check before continuing:**

- [ ] USB is connected, the battery is disconnected, and the 12 V adapter is unplugged
- [ ] Any setting line you changed is written down
- [ ] `REP` was not sent while the supply arrangement is unconfirmed

Between samples, rinse the tube with water. See [Maintenance](Maintenance).

**Next:** [Maintenance](Maintenance).
