This page mounts, wires, and checks the RheoBoardOTS - DIY panel. Start with prepared parts from [Parts to buy](Parts-to-buy) and [Parts to 3D print](Parts-to-3D-print). It ends when the hardware is assembled, the firmware has started, and USB Serial Monitor shows a first pressure reading.

Two air pumps and one valve run a REP ([What is REP?](What-is-REP)). An ESP32 drives them, and a Qwiic MicroPressure sensor reads the pressure. Solder only when a board has no headers, or an actuator lead is not fitted.

## Contents

1. [Mount the components](#step-01-mount-the-components)
2. [Connect electronics and tubing](#step-02-connect-electronics-and-tubing)
3. [Install firmware](#step-03-install-firmware)
4. [Check power and idle behavior](#step-04-check-power-and-idle-behavior)
5. [Read pressure](#step-05-read-pressure)

<a id="before-you-start"></a>

## Before you start

- Purchased parts are on [Parts to buy](Parts-to-buy). Printed parts are on [Parts to 3D print](Parts-to-3D-print).
- Wiring files: [`electronic-wiring`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/BuildYourOwn/hardware/electronic-wiring) and [`tube-wiring`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/BuildYourOwn/hardware/tube-wiring).
- Tools are on [Assembly tools](Assembly-tools).
- Read [Safety](Safety) before you connect the adapter or USB.
- The GL45 probe is not part of these steps. Its files are on [Parts to 3D print](Parts-to-3D-print#probe).

## Power

USB powers the ESP32. The [12 V adapter](Parts-to-buy) does not power the ESP32. These steps leave the battery disconnected.

Leave the adapter unplugged from the wall until [Step 04](#step-04-check-power-and-idle-behavior). After the pressure reading in [Step 05](#step-05-read-pressure), unplug it from the wall, then disconnect USB.

<a id="step-01-assemble-the-platform"></a>
<a id="step-01-mount-the-components"></a>

## Step 01: Mount the components

Printed parts come from [Parts to 3D print](Parts-to-3D-print). The seesaw, PUMP1, PUMP2, L298N #1, L298N #2, the valve, the ESP32 Thing Plus, the pressure sensor, the Qwiic Button, and the zip ties come from [Parts to buy](Parts-to-buy).

**Actions:**

1. Use one pump as PUMP1, the vacuum pump, and the other pump as PUMP2, the pressure pump. L298N #1 drives both pumps. L298N #2 drives the valve.
2. Put PUMP1 in a printed pump holder. Put PUMP2 in a printed pump holder. Put the valve on the valve bracket.
3. Join the pump holders and the valve bracket to the base panel with zip ties.
4. Fasten the seesaw, L298N #1, L298N #2, the ESP32 Thing Plus, the Qwiic MicroPressure sensor, and the Qwiic Button to the base panel with zip ties.
5. Leave a clear path for the cables and the tubing.

> **Photo to add:** Panel layout. Show the seesaw, PUMP1, PUMP2, L298N #1, L298N #2, the valve, the ESP32 Thing Plus, the pressure sensor, the Qwiic Button, the pump holders, the valve bracket, and the zip ties. Show which position is PUMP1, which position is PUMP2, and which holes hold the holders, the bracket, and each board.

**Check before continuing:**

- [ ] Zip ties hold the pump holders, the valve bracket, the seesaw, PUMP1, PUMP2, L298N #1, L298N #2, the valve, the ESP32 Thing Plus, the pressure sensor, and the Qwiic Button on the base panel
- [ ] Cables and tubing have an open path on the panel

<a id="step-02-connect-electronics-and-tubing"></a>

## Step 02: Connect electronics and tubing

Parts for this step are on [Parts to buy](Parts-to-buy). Tools are on [Assembly tools](Assembly-tools).

Keep USB disconnected, the battery disconnected, and the adapter unplugged from the wall while you wire.

<img src="https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/main/BuildYourOwn/hardware/electronic-wiring/wiring-diagram.png" alt="Electrical wiring diagram for the ESP32, seesaw, two L298N modules, pumps, and valve" width="576">

[Open the full-size diagram](https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/main/BuildYourOwn/hardware/electronic-wiring/wiring-diagram.png)

### 1. Connect the Qwiic boards

Four boards share one chain: the ESP32 Thing Plus, the Qwiic Button, the MicroPressure sensor, and the ATtiny1616 seesaw. Three Qwiic cables join them. Qwiic supplies 3.3 V and ground to the seesaw. Addresses are on [Firmware](Firmware#i2c-addresses).

1. Connect the four boards with three Qwiic cables. The order of the button, the sensor, and the seesaw does not matter.
2. Leave the seesaw `Vin` pin open.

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
3. Connect each row. On L298N #1, connect IN1 and IN3 to that module's `+5 V` terminal. On L298N #2, connect IN3 to that module's `+5 V` terminal. Do not connect the two modules' `+5 V` terminals to each other. Do not connect either `+5 V` terminal to the ESP32 or to any other 5 V source.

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

The [adapter](Parts-to-buy) plug is center-positive. The center contact is positive. The outer sleeve is negative.

1. Connect the wires from the adapter's barrel plug to the screws in this table. The center-contact wires go to both L298N motor-power screws. The outer-sleeve wires go to both L298N GND screws and the ESP32 GND pin, tied together. The physical joint between the barrel plug and those screws is not named yet.

| From | To |
|---|---|
| Wires from the barrel-plug center contact (positive) | L298N #1 motor-power screw and L298N #2 motor-power screw |
| Wires from the barrel-plug outer sleeve (negative) | L298N #1 GND, L298N #2 GND, and the ESP32 GND pin |

The outer-sleeve connection is the common ground.

> **Photo to add:** Power connection, close-up. Show the barrel-plug center contact as positive and the outer sleeve as negative. Show the adapter positive on both L298N motor-power screws. Show the adapter negative, both L298N GND screws, and the ESP32 GND pin tied together.

### 5. Check continuity

With the adapter unplugged from the wall (mains off), USB disconnected, and the battery disconnected, set the meter to continuity. [Remove power before this measurement](https://www.fluke.com/en-us/learn/blog/digital-multimeters/how-to-measure-resistance).

1. Leave the wires from the barrel plug on the screws. For each row, touch one probe to the first point and the other probe to the second point. Those points are the barrel-plug contacts and screws in the power-connection photo above.

| One probe | Other probe | Result |
|---|---|---|
| Barrel-plug center contact | L298N #1 motor-power screw | Continuity. Those two points are connected. |
| Barrel-plug center contact | L298N #2 motor-power screw | Continuity. Those two points are connected. |
| Barrel-plug outer sleeve | L298N #1 GND screw | Continuity. Those two points are connected. |
| Barrel-plug outer sleeve | L298N #2 GND screw | Continuity. Those two points are connected. |
| Barrel-plug outer sleeve | ESP32 GND pin | Continuity. Those two points are connected. |

These checks confirm the listed connections only. They do not prove the whole circuit. This check does not use an ohm threshold. A continuity indication on a listed pair means those two points are connected. A continuity indication on any other pair is not a short by itself. Do not probe from the barrel-plug center contact to a GND screw or to the ESP32 GND pin. The L298N circuitry can affect that reading, and this check does not use that path.

### 6. Connect the tubing

Port names are in [Tube ports](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/hardware/tube-wiring/README.md). The ZR370-02PM draws air in the side port and pushes it out the tubing port. Reversing the motor wires does not flip that airflow.

> **Drawing to add:** Pneumatic diagram. Label the PUMP1 side port to the valve metal pole and the PUMP1 tubing port open to atmosphere. Label the PUMP2 tubing port to the valve plastic pole and the PUMP2 side port open to atmosphere. Label the valve common to the tee, one tee branch to the MicroPressure sensor, and the other tee branch to the sensing tube. Label the phases baseline, retract, extrude, and relax.

| Valve | Seesaw pin 5 | Common connects to |
|---|---|---|
| Off | Low | Metal pole (PUMP1, vacuum) |
| On | High | Plastic pole (PUMP2, pressure) |

1. Connect each row. Join the valve common to the tee, one tee branch to the MicroPressure sensor port, and the other tee branch to the sensing tube.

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
- [ ] The two modules' `+5 V` terminals are not connected to each other
- [ ] USB is disconnected, the battery is disconnected, and the adapter is unplugged from the wall
- [ ] The meter showed continuity from the barrel-plug center contact to each motor-power screw, and from the barrel-plug outer sleeve to each L298N GND screw and the ESP32 GND pin
- [ ] PUMP1's side port goes to the valve metal pole, and its tubing port is open
- [ ] PUMP2's tubing port goes to the valve plastic pole, and its side port is open
- [ ] Valve common goes to the tee, one branch goes to the MicroPressure sensor, and the other branch goes to the sensing tube

<a id="step-03-install-firmware"></a>

## Step 03: Install firmware

Install the sketch under [Install](Firmware#install) on the Firmware page. Leave the battery disconnected. Leave the 12 V adapter unplugged from the wall.

When the [RheoBoardOTS - DIY startup check](Firmware#diy-startup-check) passes, return to [Step 04](#step-04-check-power-and-idle-behavior). Leave USB connected.

**Check before continuing:**

- [ ] The RheoBoardOTS - DIY startup check passed
- [ ] USB is connected
- [ ] The battery is disconnected
- [ ] The adapter is unplugged from the wall

<a id="step-04-check-startup-and-power"></a>
<a id="step-04-power-on-test"></a>
<a id="step-04-check-power-and-idle-behavior"></a>

## Step 04: Check power and idle behavior

Start here after the Firmware startup check has passed. USB is connected. The battery stays disconnected. The adapter is unplugged from the wall until you plug it in below.

**Actions:**

1. Set the panel on a stable surface. Leave slack in the tubing, the USB cable, and the adapter cable.
2. Read this before you plug the adapter into the wall.

The 12 V adapter feeds both L298N motor inputs directly, with no extra converters. The pumps are rated about 4.5 V and the valve about 6 V. This direct drive has been operated, including short REPs and continuous pumping. Whether that stays inside those ratings is still an open engineering question.

3. Plug the adapter into the wall. Its DC wiring stays on both L298N motor-power inputs. Leave USB connected. Leave the battery disconnected.
4. Watch the pumps and the valve with no command sent. They should stay still. If a pump or the valve moves, unplug the adapter from the wall and stop.

**Check before continuing:**

- [ ] The adapter is plugged into the wall, and its output feeds both L298N motor inputs
- [ ] USB is connected and the battery is disconnected
- [ ] With no command sent, the pumps and the valve stayed still

<a id="step-05-set-up-and-run-your-first-measurement"></a>
<a id="step-05-read-pressure"></a>

## Step 05: Read pressure

This test uses the sketch defaults on [Firmware](Firmware#defaults).

**You need:**

- USB connected, from Step 04
- The 12 V adapter plugged into the wall, from the powered check
- The battery disconnected
- Serial Monitor at 115200 baud

**Actions:**

1. In Serial Monitor, set the baud rate to **115200**. Set the line ending to Newline, Carriage return, or Both NL & CR. The sketch treats a newline or a carriage return as the end of a command.
2. Send this command. Sending `REP` operates the pumps.

```text
REP
```

3. Read the monitor while the REP runs. The sketch prints a line that begins with `#REP_START,` and then a pressure reading. During the REP it prints `#S,<ms>,<Pa>`. The last field is pressure in pascals. That field is a number. It is not `nan`, and it is not empty. The sketch also prints `#PH,<ms>,<phase>` as the phase changes. When the REP ends, it prints `#REP_END`. The sketch does not print `#S` lines while it is idle.
4. After `#REP_END`, unplug the adapter from the wall, then disconnect USB.

Treat this as a first pressure reading. It is not a calibration, and it is not a validated material measurement.

> **Photo to add:** First reading. Show real Serial Monitor lines from a REP: `#REP_START`, `#S,<ms>,<Pa>` lines whose last field is a number, and `#REP_END`.

**Check:**

- [ ] The monitor showed `#REP_START`, `#S,<ms>,<Pa>` lines during the REP, and `#REP_END`
- [ ] The last field of each `#S` line was a number, not `nan` and not empty
- [ ] After the reading, the adapter is unplugged from the wall and USB is disconnected
- [ ] The battery is disconnected

**Next:** [Maintenance](Maintenance).
