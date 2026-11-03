RheoBoard is at repository version 1. The current custom PCB revision is v1.05.

| Build | Actuation | Pressure sensing | Controller power |
|---|---|---|---|
| RheoBoardOTS - DIY | Two pumps and one valve through two L298N modules | Qwiic MicroPressure | USB to ESP32; separate 12 V adapter to drivers |
| RheoBoard v1.05 - PCB | Two pump channels and two external-valve channels | Onboard MPRLS | Separately powered ESP32 at J9; regulated 12 V to PCB |
| RheoPipette - Portable | Manual Socorex pipette with inline adapter | Qwiic MicroPressure | USB or the specified single-cell battery to ESP32 |

Dimensions and electrical values below describe the design and components. Measurement and calibration procedures are on [Calibration and measurement](Calibration-and-measurement).

## RheoBoardOTS - DIY system

From the assembly instructions:

This simple rheometer is a pneumatic retraction-extrusion system with 2 air pumps + 1 valve on a flat 3D-printed panel, driven by an ESP32 over BLE and sensed by a Qwiic MicroPressure sensor.

The sensing routine runs a REP (retraction-extrusion pulse) on command and streams a pressure trace.

Basic soldering is not required if the boards already have headers and the actuator leads are prepared.

## Panel

From [Parts to 3D print](Parts-to-3D-print):

- The CAD design for RheoBoardOTS is [`RheoBoardOTS_CAD`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/BuildYourOwn/RheoBoardOTS/cad/RheoBoardOTS_CAD): layout drawings, plates to print, the other parts to print, and a tray for each electronics board. Concept visuals are in [`concept`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/BuildYourOwn/RheoBoardOTS/cad/concept).
- Current printable meshes and their dimensions are listed on [Parts to 3D print](Parts-to-3D-print). Dimensions from the former STEP geometry do not describe the current STL files.
- The labeled overview identifies the panel components; wiring and tubing are hidden for clarity. <img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/rheoboardots-labeled-overview.png?v=b43b52849bda" width="480" alt="Labeled RheoBoardOTS panel overview"> The downloadable overview in the repository is `BuildYourOwn/RheoBoardOTS/cad/concept/panel-annotated.pdf`. The readable labels are in Step 01 of the [assembly instructions](Assembly-instructions).

The GL45 cap and tube are on [Sensing Setup](Sensing-Setup). The CAD is in [`Sensing Setup`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/Sensing%20Setup).

The current two-L298N plate is **218 × 208 × 3 mm**. Zip ties secure the pump holders and valve bracket through the plate’s 4 mm holes.

Component sizes, from the bill of materials and the component datasheets:

- <img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/air-pump-4699/air-pump-4699.jpg" width="384" alt="Adafruit 4699 air pump"> Pumps: Adafruit 4699 / ZR370-02PM, **58.2 × Ø27.0 mm nominal**
- <img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/air-valve-4663/air-valve-4663.jpg" width="384" alt="Adafruit 4663 air valve"> VALVE2: Adafruit 4663 / FA0520E, **36.02 × 14.5 mm** top-view envelope
- Adafruit PCA9685 16-channel PWM/Servo driver, product 815. I2C `0x40`.
- <img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/esp32-thing-plus/esp32-thing-plus.jpg" width="384" alt="ESP32 Thing Plus"> ESP32 Thing Plus WRL-15663: **64.77 × 22.86 mm**
- <img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/qwiic-micropressure/qwiic-micropressure.jpg" width="384" alt="Qwiic MicroPressure"> SparkFun MPRLS and <img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/qwiic-button/qwiic-button.jpg" width="384" alt="Qwiic Button"> Qwiic Button: **25.4 × 25.4 mm** each
- <img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/l298n/l298n.jpg" width="198" alt="L298N"> L298N modules: generic module dimensions vary; check your exact boards

## Bill of materials

Quantities, sources, and datasheets are on [Parts to buy](Parts-to-buy). Printed panel parts are on [Parts to 3D print](Parts-to-3D-print). The GL45 cap and tube are on [Sensing Setup](Sensing-Setup).

Pumps are rated ~4.5–5 V and the valve ~6 V. Adafruit's ~50% pump duty-cycle recommendation describes intermittent run time, not a 50% PWM ceiling; firmware may use brief higher-PWM pulses, but the pumps should not run continuously. That warning is on [Safety](Safety).

## DIY firmware

From the firmware reference. This sketch is the RheoBoardOTS DIY controller. The sketch and BLE device name are `RheoBoardOTS`. Serial baud is 115200. The DIY pin mapping is incompatible with the v1.05 PCB. See [firmware compatibility](Firmware#firmware-compatibility).

I2C addresses:

- Qwiic Button: `0x6F`
- MicroPressure (MPRLS): `0x18`
- Adafruit PCA9685, product 815: `0x40`

| Channel | Drives | Load |
|---|---|---|
| `8` | Right L298N `ENA` | Valve, OUT1/OUT2, full-on / full-off |
| `9` | Right L298N `ENB` | PUMP2, OUT3/OUT4, PWM |
| `10` | Left L298N `ENA` | PUMP1, OUT1/OUT2, PWM |
| `11` | nothing | Not wired. Parked full-off. |

Qwiic button, from the firmware reference: 1-click = REP, 2-click = latched vacuum, hold = momentary pressure.

A REP runs wait, retract, extrude, then relax in a fixed 1200 ms window (`REP_TIME`). Defaults are 250 ms baseline, 250 ms retract at 100%, and 250 ms extrude at 100%, followed by relaxation. Ramp time is 0. The saved trace has 66 slots at 18 ms spacing; delayed conversions can reuse the latest reading. Pressure is sent over BLE in pascals; the USB REP log reports phase markers and a sample count.

| OSC address | Default |
|---|---|
| `rheo/sense/rate` | 10 ms, clamped to 10–1000 ms. REP capture stays on an 18 ms grid. |
| `rheo/rep/pull/power` | 100 (%) |
| `rheo/rep/pull/time` | 250 ms, clamped to 1–5000 ms |
| `rheo/rep/push/delay` | 0 ms |
| `rheo/rep/push/power` | 100 (%) |
| `rheo/rep/push/time` | 250 ms, clamped to 1–5000 ms |
| `rheo/rep/push/ramp/start` | 0 (%) |
| `rheo/rep/push/ramp/time` | 0 ms. `0` is instant. |
| `rheo/rep/baseline/time` | 250 ms |
| `rheo/rep/interval` | 500 ms |

OSC address descriptions, serial commands, and the phase diagram are in the [firmware reference](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/code/firmware/README.md).

## Current PCB: v1.05

| Item | Specification |
|---|---|
| Board | 109 × 126.4 mm; two copper layers; 1.6 mm thick |
| Design files | KiCad 10, one schematic sheet |
| Power input | Regulated 12 V at J2 |
| Nominal rails | 4.5 V pumps, 5.4 V valves, 3.3 V logic |
| Host connection | J9 across the TCA9517A bus buffer; J1/J12/J17 are local powered sensor ports |
| Actuator control | PCA9685; valve outputs PWM5/PWM6 |
| Buttons | SW1–SW4 to external host GPIO through J19; no direct power cutoff |
| Assembly package | 142 positions, including five through-hole connectors; pumps excluded |

See [PCB Design](PCB-Design) for the circuit and connectors, and [BOM](BOM) for the matching fabrication and assembly files. The dedicated `RheoBoardPCB` sketch targets the **original v1**, whose valve outputs use a TCA9534A; it does not support v1.05. See [Firmware compatibility](Firmware#firmware-compatibility).

## RheoPipette - Portable

- Socorex pipette, inline pressure adapter, disposable tip, ESP32 Thing Plus, Qwiic Button, and Qwiic MicroPressure.
- One ESP32 tray and two copies of the MicroPressure tray, shared by the sensor and button.
- Inline-adapter mesh: approximately **19.4 × 11 × 30 mm**. Fit and calibration instructions are in its source.
- Portable battery: SparkFun PRT-26059, **3.7 V nominal, 1500 mAh**, protected single cell; **4.2 V maximum** at the Thing Plus battery connector.
- Manual plunger motion provides aspiration and dispensing; the portable build does not use the DIY pumps, L298N drivers, or 12 V adapter.

See [Portable parts to buy](Portable-parts-to-buy), [Portable parts to 3D print](Portable-parts-to-3D-print), and the [forward](Protocol-Forward-Pipette) and [reverse](Protocol-Reverse-Pipette) measurement protocols. DIY button gestures and REP timing do not describe the portable recording procedure.
