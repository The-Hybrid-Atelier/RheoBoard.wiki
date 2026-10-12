The current DIY hardware is the flat 3D-printed panel.

## Overview

This page is the RheoBoardOTS - DIY assembly guide. This simple rheometer is a pneumatic retraction-extrusion system with 2 air pumps + 1 valve on a 3D-printed panel, driven by an ESP32 over BLE and sensed by a Qwiic MicroPressure sensor. The sensing routine runs a REP (retraction-extrusion pulse) on command and streams a pressure trace.

Basic soldering is not required if the boards already have headers and the actuator leads are prepared. You need Arduino IDE familiarity and the ability to read a wiring diagram. No CAD or custom PCB work.

<img src="https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/main/BuildYourOwn/images/teaser.jpg" alt="This simple rheometer — assembled bench prototype" width="480">

## Before you start

- **Parts:** the purchased-parts list is [Parts to buy](Parts-to-buy). Printed parts are [Parts to 3D print](Parts-to-3D-print). Check both before ordering or substituting parts.
- **Design files:** [`encloser`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/BuildYourOwn/cad/encloser) (3D-printed panel), [`connector`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/BuildYourOwn/cad/connector) (sensing tube and small connector), [`electronic-wiring`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/BuildYourOwn/hardware/electronic-wiring) (electronics), and [`tube-wiring`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/BuildYourOwn/hardware/tube-wiring) (tubing).
- **Firmware and software:** [`firmware`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/code/firmware) and [`software`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/code/software).
- **Tools** (the one tools list is [Assembly tools](Assembly-tools)):
  - 3D printer (Bambu Lab, PLA, normal profile); Bambu Studio for the STEP files; a slicer or mesh viewer for the STL files
  - Flush cutters; wire strippers, small screwdriver, and multimeter; soldering iron and solder only if headers or wire leads are not already fitted
  - Computer with a data-capable micro-USB cable; Arduino IDE 2.x; git
  - Phone, tablet, or computer running **RheoData** for BLE control

## Power

Read [Safety](Safety) before you apply power.

Everyday wall power for the pumps and the valve is the Cysljoyful AC/DC adapter, model ALT-1202, on [Parts to buy](Parts-to-buy). Its output is 12 V DC, 2 A. Connect the positive conductor to the motor-power input on L298N #1 and the motor-power input on L298N #2. Tie the adapter negative, both L298N grounds, and ESP32 ground together. Pump and valve current does not go through the ESP32 5 V pin.

The air pumps (Adafruit 4699, ZR370-02PM) are rated about 4.5 V. The valve (Adafruit 4663) is rated 6 V. Those figures are the part ratings. This DIY hookup does not regulate the pump outputs to 4.5 V or the valve output to 6 V. Each L298N `+5 V` pin is that module's local regulator output. Motor power is the module's 12 V input.

Pump drive is PWM duty on L298N #1. Seesaw pin 0 drives `ENA` for the vacuum pump (PUMP1). Seesaw pin 1 drives `ENB` for the pressure pump (PUMP2). The sketch accepts 0% to 100%, and it allows 100% drive.

The valve is fully on or fully off. Seesaw pin 5 drives L298N #2 `ENB`.

These steps power the ESP32 from micro-USB. They do not connect a battery. The 12 V adapter does not power the ESP32. Leave the USB cable connected after upload so you can use the board.

1. [Assemble the platform](#step-01-assemble-the-platform)
2. [Connect electronics and tubing](#step-02-connect-electronics-and-tubing)
3. [Install firmware](#step-03-install-firmware)
4. [Power-on test](#step-04-power-on-test)
5. [Set up and run your first measurement](#step-05-set-up-and-run-your-first-measurement)

## Step 01: Assemble the platform

<img src="img/panel/panel-annotated.jpg" width="480" alt="Annotated photo of the 3D-printed panel">

The same photo is [`panel-annotated.pdf`](img/panel/panel-annotated.pdf). `encloser_pic1.jpg`, `encloser_pic2.jpg`, and `encloser_pic3.jpg` in [`panel`](img/panel) are CAD views.

**You need:** PLA; the vacuum pump (PUMP1) and the pressure pump (PUMP2); the valve; the pressure sensor; the ESP32 Thing Plus; the Qwiic Button; the Adafruit ATtiny1616 seesaw breakout (PID 5690); L298N #1 (pump driver) and L298N #2 (valve driver); a Value Plastics FTLLB220-6005 fitting; Adafruit 4661 silicone tubing (1 m, 3 mm ID, 5 mm OD, air only) for the sensing-tube test fit; 4 mm zip ties. Tools: a 3D printer, Bambu Studio, and a slicer or mesh viewer for the STL files.

### Print

1. Print [`base_panel.STEP`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/cad/encloser/part/base_panel.STEP), [`pump_holder.STEP`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/cad/encloser/part/pump_holder.STEP), and [`valve_bracket.STEP`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/cad/encloser/part/valve_bracket.STEP) from [`part`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/BuildYourOwn/cad/encloser/part) in PLA on a Bambu Lab printer, normal profile. Bambu Studio opens STEP files directly.
2. Print the sensing tube [`sensing_tube.stl`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/cad/connector/sensing_tube.stl) and the small connector [`connector_small.stl`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/cad/connector/connector_small.stl) from [`connector`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/BuildYourOwn/cad/connector). Import them at 100% scale. Dimensions are in millimetres. Use the tube for sensing.
3. Test-print check: seat the sensing-tube thread, seat the luer on the FTLLB220-6005 fitting, and seat the tubing on that fitting. Use the actual fitting. The sensing tube's luer is intended to mate with that fitting. Listen at the fitting. The tubing should stay seated, and there should be no audible leak. This guide has no pressure-hold number for this check.
4. Exactly two models are still to be added: one GL45 two-port cap, and one tube that connects to that GL45 cap. The probe uses those parts with the Adafruit 4661 tube. [`sensing_tube.stl`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/cad/connector/sensing_tube.stl) and [`connector_small.stl`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/cad/connector/connector_small.stl) are not those parts.

File names, sizes, and likely roles are listed under "Print these" on [Parts to 3D print](Parts-to-3D-print).

### Mount

5. Place the parts on the panel to match the annotated photo. That photo labels both pumps "Air pump" and both driver boards "L298N drivers". It does not mark which pump is PUMP1 or which board is L298N #1. It does not show the seesaw breakout. Hole positions are not labeled.
6. Name the parts as you fasten them:
   - PUMP1 is the vacuum pump. Its side port is the inlet. Its tubing port is the outlet, and that outlet stays open to atmosphere.
   - PUMP2 is the pressure pump.
   - L298N #1 is the pump driver. It drives PUMP1 and PUMP2.
   - L298N #2 is the valve driver.
   - Fasten the Adafruit ATtiny1616 seesaw breakout on the panel with the other boards. Step 02 wires it. The photo has no callout for it.
7. Fasten with 4 mm zip ties.
8. Confirm cable and tube clearance.

**You should now have:** the sensing-tube thread and luer seated on the FTLLB220-6005 fitting, the tubing seated on that fitting, no audible leak at the fitting, the seesaw breakout fastened on the panel with PUMP1, PUMP2, L298N #1, and L298N #2, and cable and tube clearance confirmed.

**Next:** Step 02 on this page.

## Step 02: Connect electronics and tubing

<img src="https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/main/BuildYourOwn/hardware/electronic-wiring/wiring-diagram.png" alt="Electrical wiring diagram" width="576">

Full-size electrical diagram: [`wiring-diagram.png`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/hardware/electronic-wiring/wiring-diagram.png) ([raw image](https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/main/BuildYourOwn/hardware/electronic-wiring/wiring-diagram.png)).

<img src="https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/main/BuildYourOwn/hardware/tube-wiring/tube-connection.png" alt="Pneumatic tube diagram" width="512">

Full-size tube diagram: [`tube-connection.png`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/hardware/tube-wiring/tube-connection.png) ([raw image](https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/main/BuildYourOwn/hardware/tube-wiring/tube-connection.png)).

**You need:** 3 Qwiic cables; point-to-point hookup wire for the seesaw-to-driver signals (the wiring notes do not state wire type or gauge); the 12 V adapter, left unplugged; [Adafruit 4661](https://www.adafruit.com/product/4661) silicone tubing (1 m, 3 mm ID, 5 mm OD, for air only); a tee so the sensor can join the valve common line (the tube notes do not name the tee); the printed sensing tube, small connector, and FTLLB220-6005 fitting from Step 01. Tools: flush cutters, wire strippers, a small screwdriver, and a multimeter. A soldering iron and solder only if headers or wire leads are not already fitted.

### Wire the electronics

Connect the Qwiic boards. Keep USB, the battery, and the 12 V adapter disconnected while wiring. Use three Qwiic cables to connect the ESP32 Thing Plus, Qwiic Button (`0x6F`), MicroPressure sensor (`0x18`), and ATtiny1616 seesaw (`0x49`) in one chain. Order of the three peripheral boards does not matter. Qwiic supplies the seesaw 3.3 V and common ground. Seesaw `Vin` header is not connected. Seesaw `GND` header is that same ground.

Control signals:

| From the seesaw board | To the driver | Controls |
|---|---|---|
| Pin 0 | L298N #1 ENA | Vacuum pump |
| Pin 1 | L298N #1 ENB | Pressure pump |
| Pin 5 | L298N #2 ENB | Valve |

Leave seesaw pin 4 unconnected. The earlier direct-GPIO 10 kΩ pull-downs are not used.

L298N #1 is the pump driver. Keep the `5V-EN` jumper ON. Remove the ENA and ENB jumper caps. IN1 and IN3 go to this module's `+5 V` (its local regulator output). IN2 and IN4 go to GND.

| Terminal | Connect to |
|---|---|
| `5V-EN` jumper | ON |
| ENA jumper cap | Removed |
| ENB jumper cap | Removed |
| ENA | Seesaw pin 0 |
| IN1 | This module's `+5 V` |
| IN2 | GND |
| OUT1 and OUT2 | PUMP1 (vacuum pump) |
| ENB | Seesaw pin 1 |
| IN3 | This module's `+5 V` |
| IN4 | GND |
| OUT3 and OUT4 | PUMP2 (pressure pump) |

L298N #2 is the valve driver. Keep the `5V-EN` jumper ON. Remove the ENA and ENB jumper caps. Motor A is unused. Keep this module's `+5 V` on this module. Do not tie the two modules' `+5 V` outputs together. Do not feed an external 5 V supply into a `+5 V` pin while that module's `5V-EN` jumper is ON.

| Terminal | Connect to |
|---|---|
| `5V-EN` jumper | ON |
| ENA jumper cap | Removed |
| ENB jumper cap | Removed |
| ENA, IN1, IN2, OUT1, and OUT2 (Motor A) | Not connected |
| ENB | Seesaw pin 5 |
| IN3 | This module's `+5 V` |
| IN4 | GND |
| OUT3 and OUT4 | Valve |

12 V adapter and common ground. The adapter stays unplugged. The plug on [Parts to buy](Parts-to-buy) is center-positive, 5.5 mm outside and 2.5 mm inside. The wiring notes do not name a jack or pigtail that mates this plug to the L298N terminals. Land the positive conductor on both motor-power inputs, and land the negative conductor on the common ground.

| Conductor | Connect to |
|---|---|
| Adapter positive (center contact) | L298N #1 motor-power input and L298N #2 motor-power input |
| Adapter negative (barrel sleeve) | L298N #1 GND, L298N #2 GND, and ESP32 GND |

Continuity check, before any power. Set the multimeter to resistance mode. Keep the adapter unplugged from the wall. This guide does not give an ohm value. The wiring diagram routes +12 V only to the two L298N motor inputs.

| Where | What to do | Result |
|---|---|---|
| Adapter positive conductor and L298N #1 motor-power input | Probe those two points | Continuity |
| Adapter positive conductor and L298N #2 motor-power input | Probe those two points | Continuity |
| Adapter negative, L298N #1 GND, L298N #2 GND, and ESP32 GND | Probe those grounds in pairs | Continuity between them |
| Adapter positive conductor and the ESP32 5 V pin | Probe those two points | No continuity |
| Adapter positive conductor and the ESP32 USB power line | Probe those two points | No continuity |

### Connect the tubing

Connect the pneumatic tubing as in [`README.md`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/hardware/tube-wiring/README.md) and the table below. The pump and valve plumbing is switched-port "flip" plumbing.

With the valve off, seesaw pin 5 is LOW and the common port connects to the metal pole (PUMP1, vacuum). With the valve on, seesaw pin 5 is HIGH and the common port connects to the plastic pole (PUMP2, pressure).

| Port | Destination |
|---|---|
| PUMP1 side port (inlet) | Valve metal pole |
| PUMP1 tubing port (outlet) | Open to atmosphere |
| PUMP2 tubing port (outlet) | Valve plastic pole |
| PUMP2 side port (inlet) | Open to atmosphere |
| Valve common | Shared line. Tee the pressure sensor into this line. The chamber or nozzle is the open end of the sensed line. |

Reversing the pump motor wires does not flip airflow. The ZR370-02PM draws air in the side port and pushes it out the tubing port.

The sensing tube's luer is intended to mate with the FTLLB220-6005 fitting. The tube notes do not yet say how that fitting, the small connector, and the sensing tube join the shared line, or which tee to use.

**You should now have:** three Qwiic cables joining the four boards, seesaw pin 4 unconnected, both `5V-EN` jumpers ON, the ENA and ENB jumper caps removed, L298N #2 Motor A unconnected, the two `+5 V` outputs not tied together, continuity from the adapter positive conductor to both motor-power inputs, continuity across the common grounds, no continuity from that positive conductor to the ESP32 5 V pin or the USB power line, and the tubing on the ports in the table above. Micro-USB, the battery, and the 12 V adapter are still disconnected.

**Next:** Step 03 on this page.

## Step 03: Install firmware

The sketch is in [`firmware`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/code/firmware). The steps are below. The entry point is [`2P1V_Adafruit.ino`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/code/firmware/2P1V_Adafruit/2P1V_Adafruit.ino). RheoData notes are in [`software`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/code/software).

**You need:** a data-capable micro-USB cable, a computer, Arduino IDE 2.x, and git.

1. In Arduino IDE, install the `esp32` boards package by Espressif Systems. Additional Boards Manager URL: `https://espressif.github.io/arduino-esp32/package_esp32_index.json`.
2. Install these libraries from Library Manager: SparkFun Qwiic Button, SparkFun MicroPressure, Adafruit seesaw Library, and OSC by Adrian Freed.
3. Install ThingPlusBLEOSC by hand:

```bash
cd ~/Documents/Arduino/libraries
git clone https://github.com/cearto/ThingPlusBLEOSC.git
```

Restart Arduino IDE after the clone.

4. Open `2P1V_Adafruit.ino`. Select board **SparkFun ESP32 Thing Plus** and the micro-USB port.
5. Upload. Open Serial Monitor at 115200. You should see `Qwiic button ready (1-click=REP, 2-click=suck, hold=blow).` and `2P1V_Adafruit initialized. Send rheo/api for supported commands.` On that ready line, suck is latched vacuum and blow is momentary pressure. If the button line says `Qwiic button not found`, recheck that board before you use the button. If you see `not found on Qwiic bus` or `HAL init failed`, stop and recheck the Qwiic chain. Do not apply 12 V.
6. Leave the micro-USB cable connected. These steps do not connect a battery. The 12 V adapter stays unplugged until Step 04.

**You should now see:** `2P1V_Adafruit initialized. Send rheo/api for supported commands.` in Serial Monitor at 115200, with the micro-USB cable still connected and the 12 V adapter still unplugged.

**Next:** Step 04 on this page.

## Step 04: Power-on test

**You need:** the 12 V adapter, the micro-USB cable, Serial Monitor, and a multimeter.

1. Place the unit on a stable surface. Inspect the tubing and leave slack in the tubing and in both power cables.
2. Leave the 12 V adapter unplugged. Repeat the resistance-mode check from Step 02. Expect continuity from the adapter positive conductor to both motor-power inputs, continuity across the common grounds, and no continuity from that positive conductor to the ESP32 5 V pin or the USB power line.
3. Power the ESP32 from micro-USB. Leave that cable connected. Do not feed 12 V into the ESP32.
4. Open Serial Monitor at 115200. Confirm `Qwiic button ready (1-click=REP, 2-click=suck, hold=blow).` and `2P1V_Adafruit initialized. Send rheo/api for supported commands.` There should be no `not found on Qwiic bus` line and no `HAL init failed` line.
5. With the firmware at safe idle, plug in the 12 V adapter. The pumps and the valve should stay still. If either moves, or if a pump or a driver is hot to the touch, unplug the adapter. This guide does not give a current or temperature number for that check.
6. The sketch does not print pressure while it is idle. In Serial Monitor, type `REP` and send it. The pumps then run for that REP. During the REP the monitor prints `#PH,<ms>,BASELINE` while the pumps are still off, then later phase lines, and `#S,<ms>,<Pa>` lines. The last number on a `#S` line is pressure in pascals, to one decimal place. This guide does not give a numeric ambient pass/fail for those readings.

**You should now see:** the Qwiic button, MPRLS, and seesaw board found (the ready line and the initialized line, with no `not found on Qwiic bus` line and no `HAL init failed` line), the pumps and the valve still when 12 V is first applied, then `#S,<ms>,<Pa>` lines after you send `REP`.

**Next:** Step 05 on this page.

## Step 05: Set up and run your first measurement

<img src="https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/main/BuildYourOwn/images/teaser.jpg" alt="Assembled RheoBoard bench prototype" width="384">

The sketch uses runtime settings. They are held in RAM for this power cycle and reset when power is removed. This guide does not define a calibration procedure. Parameter definitions and defaults are in [`README.md`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/code/firmware/README.md).

**You need:** a sample in a GL45 lab reagent bottle (recommended). A beaker, cup, or any other fluid container is also fine. The probe also uses the Adafruit 4661 tube. The chamber/nozzle is held at one fixture position. Tools: a phone, tablet, or computer running RheoData, and a computer with Serial Monitor for the serial controls in [`README.md`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/code/firmware/README.md).

Defaults, held in RAM for this power cycle: pull power 54%, pull time 315 ms, push power 100%, push time 345 ms, push ramp start 40%, push ramp time 300 ms, baseline time 420 ms, interval 500 ms, sample period 10 ms. The whole REP window is 1200 ms: baseline, retract, extrude, relax. The Qwiic button is 1-click = REP, 2-click = latched vacuum, hold = momentary pressure.

1. Position the chamber/nozzle repeatably at the sample.
2. Open RheoData and connect to the advertised name `2P1V_Adafruit`. The [Software](Software) page does not yet have a download link or a success screenshot. Expected result: the name `2P1V_Adafruit` appears, and a REP trace shows after you run one.
3. Run several REPs with no sample. One REP is serial `REP`, Qwiic button 1-click, or BLE `rheo/rep`. Three REPs in a row are BLE `rheo/rep/triad` (500 ms apart at the default interval). You should see three traces of the same shape in RheoData. A defined pass/fail calibration is not in this guide yet.
4. Measure the sample and confirm its pressure trace appears in RheoData. Pressure samples on the serial line are `#S,<ms>,<Pa>` while a REP is recording. The same samples go out over BLE as `/rheo/sense/air`, in pascals, while that recording is running. The sketch does not print pressure while idle.
5. Use [`README.md`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/code/firmware/README.md) for BLE, button, serial, and debug controls.
6. These runtime settings are held in RAM for this power cycle and reset when power is removed. When you read or set a REP parameter over BLE, Serial Monitor prints the address and the current value, for example `/rheo/rep/pull/power=54`. Write those lines down. The sketch does not save them. `/db/save` only signals the end of a REP recording.

Use the same fixture position for later comparable measurements.

**You should now see:** the name `2P1V_Adafruit` in RheoData, three traces of the same shape from REPs with no sample, then the sample's pressure trace. The settings you used are written down. They reset when power is removed.

Between samples, rinse the tube with water. [Maintenance](Maintenance) records that.

**Next:** [Firmware](Firmware).
