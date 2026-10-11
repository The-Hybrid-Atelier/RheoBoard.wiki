The current DIY hardware is the flat 3D-printed panel.

## Overview

This page is the RheoBoardOTS - DIY assembly guide. This simple rheometer is a pneumatic retraction-extrusion system with 2 air pumps + 1 valve on a 3D-printed panel, driven by an ESP32 over BLE and sensed by a Qwiic MicroPressure sensor. The sensing routine runs a REP (retraction-extrusion pulse) on command and streams a pressure trace.

Basic soldering is not required if the boards already have headers and the actuator leads are prepared. You need Arduino IDE familiarity and the ability to read a wiring diagram. No CAD or custom PCB work.

<img src="https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/main/BuildYourOwn/images/teaser.jpg" alt="This simple rheometer — assembled bench prototype" width="480">

## Before you start

- **Parts:** the purchased-parts list is [Parts to buy](Parts-to-buy). Printed parts are [Parts to 3D print](Parts-to-3D-print). Check both before ordering or substituting parts. `BuildYourOwn/hardware/README.md` points at those pages.
- **Design files:** [`BuildYourOwn/cad/encloser/`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/BuildYourOwn/cad/encloser) (3D-printed panel), [`BuildYourOwn/cad/connector/`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/BuildYourOwn/cad/connector) (sensing tube and small connector), [`BuildYourOwn/hardware/electronic-wiring/`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/BuildYourOwn/hardware/electronic-wiring) (electronics), and [`BuildYourOwn/hardware/tube-wiring/`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/BuildYourOwn/hardware/tube-wiring) (tubing).
- **Firmware and software:** [`code/firmware/`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/code/firmware) and [`code/software/`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/code/software). Both apply to RheoBoardOTS - DIY, RheoBoard_v1 - PCB, and RheoBoardPipette - Portable.
- **Tools** (the one tools list is [Assembly tools](Assembly-tools); open gaps stay in [`docs/assembly-tools.md`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/docs/assembly-tools.md)):
  - 3D printer (Bambu Lab, PLA, normal profile); Bambu Studio for the STEP files; a slicer or mesh viewer for the STL files
  - Flush cutters; wire strippers, small screwdriver, and multimeter; soldering iron and solder only if headers or wire leads are not already fitted
  - Computer with a data-capable micro-USB cable; Arduino IDE 2.x; git
  - Phone, tablet, or computer running **RheoData** for BLE control

## Power

Everyday wall power for RheoBoardOTS - DIY and for RheoBoard_v1 - PCB is a 12 V plug. On RheoBoardOTS - DIY that plug is the Cysljoyful AC/DC adapter, model ALT-1202, on [Parts to buy](Parts-to-buy). It feeds the pump and valve supplies. Pump and valve current does not go through the ESP32 5 V pin. PWM on the L298N ENA and ENB pins limits the effective voltage to the pumps (about 4.5 V rated) and the valve (about 6 V rated).

USB uploads firmware to the SparkFun ESP32 Thing Plus ([Step 03](#step-03-install-firmware)). After upload, USB may be disconnected.

Portable power is a [SparkFun Lithium Ion Battery 1500 mAh, IEC62133 certified (SKU PRT-26059)](https://www.sparkfun.com/lithium-ion-battery-1500mah-iec62133-certified.html): nominal 3.7 V, 1500 mAh, terminated with a 2-pin JST-PH connector (2 mm pin spacing), with built-in protection, and it plugs into the ESP32 Thing Plus JST battery connector ([schematic](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/hardware/references/datasheets/ESP32_Thing_Plus_Schematic.pdf) V_BATT, 4.2 V maximum).

1. [Assemble the platform](#step-01-assemble-the-platform)
2. [Connect electronics and tubing](#step-02-connect-electronics-and-tubing)
3. [Install firmware](#step-03-install-firmware)
4. [Power-on test](#step-04-power-on-test)
5. [Calibrate and use](#step-05-calibrate-and-use)

## Step 01: Assemble the platform

<img src="img/panel/panel-annotated.jpg" width="480" alt="Annotated photo of the 3D-printed panel">

The same photo is [`img/panel/panel-annotated.pdf`](img/panel/panel-annotated.pdf), copied from [`BuildYourOwn/cad/encloser/panel-annotated.pdf`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/cad/encloser/panel-annotated.pdf). That folder name stays `BuildYourOwn/cad/encloser/`. `encloser_pic1.jpg`, `encloser_pic2.jpg`, and `encloser_pic3.jpg` in [`img/panel/`](img/panel) are CAD views copied from beside the print files.

**You need:** PLA; the two air pumps, the valve, the pressure sensor, the ESP32 Thing Plus, the Qwiic Button, and the two L298N drivers; a Value Plastics FTLLB220-6005 fitting; Adafruit 4661 silicone tubing (1 m, 3 mm ID, 5 mm OD, air only) for the sensing-tube test fit; 4 mm zip ties. A zip-tie count is not stated. Tools: a 3D printer, Bambu Studio, and a slicer or mesh viewer for the STL files.

### Print

1. Print the panel parts (the STEP files in [`BuildYourOwn/cad/encloser/part/`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/BuildYourOwn/cad/encloser/part)) in PLA on a Bambu Lab printer, normal profile. Bambu Studio opens STEP files directly. The annotated photo does not label `part_04.STEP` or `part_05.STEP`.
2. Print the sensing tube [`sensing_tube.stl`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/cad/connector/sensing_tube.stl) and the small connector [`connector_small.stl`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/cad/connector/connector_small.stl) from [`BuildYourOwn/cad/connector/`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/BuildYourOwn/cad/connector). Import them at 100% scale. Dimensions are in millimetres. These two files are not the probe.
3. Test-print check: verify the thread, luer, tubing, airflow, and leak-tight fit with the real hardware. The sensing tube's luer is intended to mate with the FTLLB220-6005 fitting. Confirm the fit with the actual fitting.
4. Exactly two models are still to be added, because the files are not in the repository: one GL45 two-port cap, and one tube that connects to that GL45 cap. The probe uses those parts with the Adafruit 4661 tube. [`sensing_tube.stl`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/cad/connector/sensing_tube.stl) and [`connector_small.stl`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/cad/connector/connector_small.stl) are not those parts.

File names, sizes, and likely roles are listed under "Print these" on [Parts to 3D print](Parts-to-3D-print). Copy counts, orientation, and supports that are still open stay in [`docs/parts-to-3d-print.md`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/docs/parts-to-3d-print.md).

### Mount

5. Place the labeled parts on the panel to match the annotated panel photo. "3-D-printed panel" points at the flat panel. "Air pump" appears twice, once on each pump along the top. "Pressure sensor" is the board between the pumps. "ESP32 Thing Plus" is on the left. "Qwiic Button" is on the right. "Valve" is in the center. "L298N drivers" are the two boards along the bottom. The callout does not say which L298N is which. Hole positions are not labeled. Which L298N is which stays open in [`docs/panel-layout.md`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/docs/panel-layout.md).
6. Fasten with 4 mm zip ties. The files stay in [`BuildYourOwn/cad/encloser/`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/BuildYourOwn/cad/encloser).
7. Confirm cable and tube clearance.

**You should now have:** the sensing-tube thread, luer, tubing, airflow, and leak-tight fit checked, and cable and tube clearance confirmed after the parts are placed as in the photo.

**Next:** Step 02 on this page.

## Step 02: Connect electronics and tubing

<img src="https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/main/BuildYourOwn/hardware/electronic-wiring/wiring-diagram.png" alt="Electrical wiring diagram" width="576">

<img src="https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/main/BuildYourOwn/hardware/tube-wiring/tube-connection.png" alt="Pneumatic tube diagram" width="512">

**You need:** 3 Qwiic cables; discrete point-to-point wire for the seesaw-to-driver signals; the 12 V adapter, left unplugged; [Adafruit 4661](https://www.adafruit.com/product/4661) silicone tubing (1 m, 3 mm ID, 5 mm OD, for air only); a tee for the sensor; the printed sensing tube, small connector, and FTLLB220-6005 fitting from Step 01. Tools: flush cutters, wire strippers, a small screwdriver, and a multimeter. A soldering iron and solder only if headers or wire leads are not already fitted.

Leave micro-USB and the 12 V adapter disconnected. Wire every connection as listed below and in the diagram.

### Wire the electronics

1. Daisy-chain one Qwiic cable from the ESP32 Thing Plus to the Qwiic Button (`0x6F`), the MPRLS pressure sensor (`0x18`), and the Adafruit ATtiny1616 seesaw breakout (`0x49`). Order along the chain does not matter. Qwiic supplies the seesaw board's 3.3 V and common ground. The seesaw `Vin` header pin is not connected. The seesaw `GND` header pin is that same common ground.
2. Run three discrete wires from the seesaw to the drivers. Pin `0` (PWM) to L298N #1 `ENA`. Pin `1` (PWM) to L298N #1 `ENB`. Pin `5` (digital) to L298N #2 `ENB`. Pin `4` is reserved and is not connected. The earlier direct-GPIO build's 10 kΩ pull-down resistors are not used with this seesaw path.
3. On L298N #1 (pumps): keep the `5V-EN` jumper ON and remove the ENA/ENB jumper caps. Use that module's local +5 V for IN1 and IN3. Connect IN2 and IN4 to GND. OUT1/OUT2 go to PUMP1 (vacuum). OUT3/OUT4 go to PUMP2 (pressure).
4. On L298N #2 (valve): keep `5V-EN` ON and remove the ENA/ENB jumper caps. Motor A is unused: ENA, IN1, IN2, and OUT1/OUT2 are not connected. Motor B drives the valve: ENB is seesaw pin `5`, IN3 is +5 V, IN4 is GND, and OUT3/OUT4 go to the valve. Keep each module's +5 V output on that module. Do not tie the two modules' +5 V outputs together or feed external 5 V while a `5V-EN` jumper is installed.
5. Connect the 12 V adapter to both L298N motor-power inputs, and tie adapter ground, both L298N grounds, and ESP32 ground together. Do not plug the adapter in yet.
6. Confirm both `5V-EN` jumpers are ON, the used ENA/ENB jumper caps are removed, L298N #2 Motor A is not connected, all grounds are common, and no pump or valve is powered from the ESP32.
7. Continuity-check the wiring before applying power.

### Connect the tubing

Connect the pneumatic tubing exactly as shown in [`BuildYourOwn/hardware/tube-wiring/README.md`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/hardware/tube-wiring/README.md) and below.

The pump and valve plumbing is switched-port "flip" plumbing.

8. PUMP1 side port (inlet) goes to the valve metal pole. PUMP1 tubing port (outlet) is open to atmosphere.
9. PUMP2 tubing port (outlet) goes to the valve plastic pole. PUMP2 side port (inlet) is open to atmosphere.
10. The valve common port is the shared line. The pressure sensor is teed into that line. The chamber/nozzle is the open end of the sensed line.

Reversing the pump motor wires does not flip airflow. The ZR370-02PM draws air in the side port and pushes it out the tubing port.

**You should now have:** both `5V-EN` jumpers ON, the used ENA/ENB jumper caps removed, L298N #2 Motor A not connected, all grounds common, each L298N +5 V output local to its own module, no pump or valve powered from the ESP32, a continuity check done, and tubing connected as in the tube diagram. Micro-USB and the 12 V adapter are still disconnected.

**Next:** Step 03 on this page.

## Step 03: Install firmware

The sketch is in [`code/firmware/`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/code/firmware). The steps are below. The [Code](Code) page names this same install and the ESP32 Dev Module option. The entry point is [`code/firmware/2P1V_Adafruit/2P1V_Adafruit.ino`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/code/firmware/2P1V_Adafruit/2P1V_Adafruit.ino). RheoData notes are in [`code/software/`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/code/software). Those two folders are shared by RheoBoardOTS - DIY, RheoBoard_v1 - PCB, and RheoBoardPipette - Portable.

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
5. Upload. Open Serial Monitor at 115200 and confirm `2P1V_Adafruit initialized`.
6. After upload, USB may be disconnected. Portable power is the PRT-26059 battery on the ESP32 JST connector.

**You should now see:** `2P1V_Adafruit initialized` in Serial Monitor at 115200.

**Next:** Step 04 on this page.

## Step 04: Power-on test

**You need:** the 12 V adapter, the micro-USB cable, Serial Monitor, and a multimeter. A phone, tablet, or computer running RheoData is for the last check.

1. Place the unit on a stable surface. Inspect the tubing and leave slack in the tubing and in both power cables.
2. Leave the 12 V adapter unplugged. Confirm ESP32 GND, both L298N GNDs, and the adapter negative are tied together. Confirm adapter positive reaches both L298N motor-power inputs.
3. Power the ESP32 from micro-USB. Do not feed 12 V into the ESP32.
4. Open Serial Monitor at 115200. Confirm the MPRLS, Qwiic Button, and seesaw board are found. There should be no "not found on Qwiic bus" line and no HAL-init error.
5. With the firmware at safe idle, plug in the 12 V adapter. Watch for unexpected pump or valve movement, excessive current, or heat. Disconnect immediately if any appears.
6. Confirm the MPRLS reads near ambient, then connect RheoData to `2P1V_Adafruit`.

**You should now see:** the MPRLS, Qwiic Button, and seesaw board found, and no unexpected pump or valve movement, excessive current, or heat after the 12 V adapter is plugged in.

**Next:** Step 05 on this page.

## Step 05: Calibrate and use

<img src="https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/main/BuildYourOwn/images/teaser.jpg" alt="Assembled RheoBoard bench prototype" width="384">

RheoBoard uses runtime BLE parameters rather than a one-shot calibration. Parameter definitions and defaults are maintained in [`code/firmware/README.md`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/code/firmware/README.md).

**You need:** a sample in a GL45 lab reagent bottle (recommended). A beaker, cup, or any other fluid container is also fine. The two probe files from Step 01 are still missing. The probe also uses the Adafruit 4661 tube. The chamber/nozzle is held at one fixture position. Tools: a phone, tablet, or computer running RheoData, and a computer with Serial Monitor for the serial controls in [`code/firmware/README.md`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/code/firmware/README.md).

Defaults, held in RAM for this power cycle: pull power 54%, pull time 315 ms, push power 100%, push time 345 ms, push ramp start 40%, push ramp time 300 ms, baseline time 420 ms, interval 500 ms, sample period 10 ms. The whole REP window is 1500 ms: baseline, retract, extrude, relax. The Qwiic button is 1-click = REP, 2-click = latched vacuum, hold = momentary pressure.

### Calibrate

1. Position the chamber/nozzle repeatably at the sample.
2. Let the MPRLS stabilize, then run several REPs with no sample.
3. Tune baseline, retract, extrude, ramp, and sampling until a triad produces three repeatable traces.

### Measure

4. Measure the sample and confirm its pressure trace appears in RheoData.
5. Use [`code/firmware/README.md`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/code/firmware/README.md) for BLE, button, serial, and debug controls.
6. Save the verified settings and use the same fixture position for later comparable measurements.

**You should now see:** three repeatable traces from a triad, then the sample's pressure trace in RheoData.

Between samples, rinse the tube with water. [Maintenance](Maintenance) records that ([`docs/maintenance.md`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/docs/maintenance.md)).

**Next:** [Code](Code).
