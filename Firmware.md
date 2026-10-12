The shared sketch is [`2P1V_Adafruit.ino`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/code/firmware/2P1V_Adafruit/2P1V_Adafruit.ino) in [`2P1V_Adafruit`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/code/firmware/2P1V_Adafruit). Use Arduino IDE 2.x and the board **SparkFun ESP32 Thing Plus**. This page applies to RheoBoardOTS - DIY, RheoBoard_v1 - PCB, and RheoBoardPipette - Portable. DIY install steps are [Step 03 of the assembly instructions](Assembly-instructions#step-03-install-firmware). The pin map is in [Firmware controls](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/code/firmware/README.md). RheoData notes are in [`software`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/code/software).

## Install

Open the whole `2P1V_Adafruit` folder. The folder name has to match `2P1V_Adafruit.ino`. Keep the `.ino`, `.h`, and `.cpp` files in that folder.

In Settings (macOS) or Preferences (Windows and Linux), paste this URL into Additional boards manager URLs:

```text
https://espressif.github.io/arduino-esp32/package_esp32_index.json
```

Install the `esp32` package by Espressif Systems from Boards Manager.

| Library | Where |
|---|---|
| SparkFun Qwiic Button | Library Manager |
| SparkFun MicroPressure | Library Manager |
| Adafruit seesaw Library | Library Manager |
| OSC by Adrian Freed | Library Manager |
| ThingPlusBLEOSC | Sketchbook `libraries` folder. Clone `https://github.com/cearto/ThingPlusBLEOSC.git`. |

The sketchbook location is in that same Settings or Preferences window. On macOS, the usual location, if you have not moved the sketchbook, is `~/Documents/Arduino`. Clone into the `libraries` folder there, or into the `libraries` folder Preferences shows. Quit Arduino IDE and open it again after the clone.

Connect the micro-USB cable. Select **SparkFun ESP32 Thing Plus** and the port for that cable. Upload. Open Serial Monitor at 115200. The startup line is:

```text
2P1V_Adafruit initialized. Send rheo/api for supported commands.
```

On the DIY panel, these steps do not connect a battery, and the 12 V adapter does not power the ESP32. Leave USB connected to use the board.

## REP timing

A REP in this sketch runs baseline, then retract, then extrude, then relax, inside a 1200 ms window (`REP_TIME` in `RheoSystem.h`). The relax portion is the time left in that window after baseline, valve settle, retract, and extrude.

At startup the sketch turns both pumps off and sets the valve output low.

Serial `REP` runs one REP. The BLE address for one REP is `/rheo/rep`. The BLE address for three REPs is `/rheo/rep/triad`.

The default interval is 500 ms (`REP_INTERVAL_MS`). In a triad, that value is the gap after one REP finishes, before the next REP starts.

## After the first measurement

These commands run the pumps or the valve.

The 12 V adapter feeds both L298N motor inputs directly, with no extra converters. The pumps are rated about 4.5 V and the valve about 6 V. This direct drive has been operated, including short REPs and continuous pumping. Whether that stays inside those ratings is still an open engineering question.

The serial parser treats a newline or a carriage return as the end of a command. In Serial Monitor, set the line ending to Newline, Carriage return, or Both NL & CR.

| Command | Where | Effect |
|---|---|---|
| `REP` | USB serial | One REP. This runs the pumps. |
| `STOP` | USB serial | Abort a REP or a continuous pump test. |
| `PUMP1 <pct>` | USB serial | Run the vacuum pump until `STOP`. |
| `PUMP2 <pct>` | USB serial | Run the pressure pump until `STOP`. |
| `/rheo/rep` | BLE | One REP. |
| `/rheo/rep/triad` | BLE | Three REPs. The gap after each REP is `/rheo/rep/interval`. |
| `/rheo/stop` | BLE | Abort the REP and cancel the triad. |
| One click | Qwiic Button | One REP. |
| Two clicks | Qwiic Button | Latch the vacuum pump. Two clicks again release it. |
| Hold | Qwiic Button | Momentary pressure until you release. |

## Defaults

These values are held in RAM. They reset when power is removed.

| Setting | BLE address | Default |
|---|---|---|
| Pull power | `/rheo/rep/pull/power` | 54% |
| Pull time | `/rheo/rep/pull/time` | 315 ms |
| Push power | `/rheo/rep/push/power` | 100% |
| Push time | `/rheo/rep/push/time` | 345 ms |
| Push ramp start | `/rheo/rep/push/ramp/start` | 40% |
| Push ramp time | `/rheo/rep/push/ramp/time` | 300 ms |
| Baseline time | `/rheo/rep/baseline/time` | 420 ms |
| Interval | `/rheo/rep/interval` | 500 ms after a REP finishes |
| Sample period | `/rheo/sense/rate` | 10 ms |

Push power of 100% is the sketch default. On the DIY panel it is not a confirmed voltage at the pump.

When you read or set one of these over BLE, Serial Monitor prints the address and the value, for example `/rheo/rep/pull/power=54`.

`/db/save` is sent when a REP recording ends. It does not save these settings.

USB serial prints pressure as `#S,<ms>,<Pa>` while a recording or a pump test is running. The same samples go out on BLE as `/rheo/sense/air`, in pascals, while a REP recording is running. The sketch does not print pressure while it is idle.
