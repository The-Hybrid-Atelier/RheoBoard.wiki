The sketch is [`RheoBoardOTS.ino`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/code/firmware/RheoBoardOTS/RheoBoardOTS.ino) in [`RheoBoardOTS`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/code/firmware/RheoBoardOTS). It is the RheoBoardOTS DIY controller. Use Arduino IDE 2.x and the board **SparkFun ESP32 Thing Plus**.

<a id="firmware-compatibility"></a>

## Firmware compatibility

| Hardware | Firmware |
|---|---|
| RheoBoardOTS - DIY | `code/firmware/RheoBoardOTS`; default DIY profile. Install instructions below. |
| Current v2 PCB | PCA9685 I²C address `0x55`. Pumps use channels 14 and 15. Valves use channels 4 and 5. The published DIY and original-v1 sketches target `0x40`. [PCB Design](RheoBoard_v2-PCB-Design) |
| Original v1 PCB | Dedicated [`code/RheoBoardPCB`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/code/RheoBoardPCB), using both valves and four PCB buttons. Follow that folder's build and connection instructions. |
| Earlier v1.05 PCB | PWM0–PWM4 drive the pumps and PWM5–PWM6 drive the valves. PWM8–PWM10 are unconnected. The published sketches use different mappings. |
| RheoPipette | The DIY and PCB sketches are not the portable recording program. Use the [portable protocols](Protocol) for the measurement sequence. |

The shared OTS sketch also retains an experimental original-v1 profile, documented in its repository README. It is separate from the dedicated two-valve `RheoBoardPCB` program. The instructions below apply to the default DIY build.

The channel map is in [Firmware controls](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/code/firmware/README.md). RheoData is on [Software](Software).

RheoBoardOTS - DIY builders reach this page from [Assembly Step 06](Assembly-instructions#install-firmware).

<a id="install"></a>

## Install

1. Download the repository.

```bash
git clone https://github.com/The-Hybrid-Atelier/RheoBoard.git
```

2. Open `RheoBoard/code/firmware/RheoBoardOTS/`. It holds `RheoBoardOTS.ino`, `PneumaticSystem.h`, `PneumaticSystem.cpp`, `RheoSystem.h`, `RheoSystem.cpp`, `RoutinePlayer.h`, and `RoutinePlayer.cpp`. In Arduino IDE, open `RheoBoardOTS.ino`. Leave the folder name as `RheoBoardOTS`. The folder name has to match `RheoBoardOTS.ino`.
3. Open Settings (macOS) or Preferences (Windows and Linux). Paste this URL into Additional boards manager URLs.

```text
https://espressif.github.io/arduino-esp32/package_esp32_index.json
```

4. Open Boards Manager. Install the `esp32` package by Espressif Systems, version **2.0.11**, the verified core for this sketch.
5. Install these libraries from Library Manager.

| Library | Where |
|---|---|
| SparkFun Qwiic Button | Library Manager |
| SparkFun MicroPressure | Library Manager |
| Adafruit PWM Servo Driver | Library Manager |
| Adafruit BusIO | Library Manager. Adafruit PWM Servo Driver needs it. |
| OSC by Adrian Freed | Library Manager |

6. Find the sketchbook location in that same Settings or Preferences window. If you have not moved the sketchbook, the usual macOS location is `~/Documents/Arduino`. Use the sketchbook location shown in Settings or Preferences.
7. Create the sketchbook `libraries` folder if it is missing. Run these commands in that folder. For the usual macOS sketchbook:

```bash
mkdir -p ~/Documents/Arduino/libraries
cd ~/Documents/Arduino/libraries
git clone https://github.com/cearto/ThingPlusBLEOSC.git
```

If the sketchbook location is different, create `libraries` in that sketchbook if the folder is missing, then run `git clone https://github.com/cearto/ThingPlusBLEOSC.git` in that `libraries` folder.

8. Quit Arduino IDE and open it again.
9. Connect the micro-USB cable to the ESP32 and the computer. Then select the board **SparkFun ESP32 Thing Plus** and the port for that cable.
10. Upload. Leave the 12 V adapter unplugged from the wall. The boot log pulses PCA9685 channel 9 three times, then channel 8 three times, then parks both full-off.
11. Open Serial Monitor. Set the baud rate to **115200**.
12. Find this line.

```text
RheoBoardOTS initialized. Send rheo/api for supported commands.
```

When the PCA9685 answers, the monitor also prints these boot lines before that one:

```text
PneumaticSystem: PCA9685 addr 0x40, setPWMFreq(1000), totem-pole.
PneumaticSystem: INA is ENA (OUT1/OUT2), INB is ENB (OUT3/OUT4).
PneumaticSystem: ch 8 = RIGHT ENA valve, ch 9 = RIGHT ENB pressure pump.
PneumaticSystem: ch 10 = LEFT ENA vacuum pump. LEFT ENB is tied to GND.
PneumaticSystem: ch 11 is not connected and is held full-off.
PneumaticSystem: pulsing channel 9 (extrude pump, RIGHT L298N ENB).
PneumaticSystem: channel 9 parked full-off.
PneumaticSystem: pulsing channel 8 (valve, RIGHT L298N ENA). Meter OUT1-OUT2.
```

When the Qwiic Button is found, the monitor prints one of these lines:

```text
Qwiic button ready (1-click=REP, 2-click=suck, hold=blow). at-boot pressed=no
```

```text
Qwiic button ready (1-click=REP, 2-click=suck, hold=blow). at-boot pressed=yes (blow armed after release)
```

The initialized line is the startup check. If that output was missed, press the board reset button once, with Serial Monitor already open at 115200 and the 12 V adapter unplugged from the wall, and read the line once.

**Check:**

- [ ] The open folder is named `RheoBoardOTS` and contains the `.ino`, `.h`, and `.cpp` files
- [ ] USB was connected before its port was selected
- [ ] The board is SparkFun ESP32 Thing Plus
- [ ] Serial Monitor baud is 115200
- [ ] The monitor shows `RheoBoardOTS initialized. Send rheo/api for supported commands.`
- [ ] The monitor does not show `PneumaticSystem: hardware initialization failed; actuation disabled. Check the selected hardware profile, supplies and I2C devices.`

Continue at [RheoBoardOTS - DIY startup check](#diy-startup-check).

<a id="diy-startup-check"></a>

### RheoBoardOTS - DIY startup check

Leave the 12 V adapter unplugged from the wall. Leave USB connected. USB powers the ESP32. The 12 V adapter does not.

The startup line in [Install](#install) is the one successful check. When that line was already visible, the check is complete. When the startup output was missed, press the board reset button with Serial Monitor already open at 115200 and the 12 V adapter unplugged from the wall, and read the line once.

If a startup line names a missing board, follow that row. Those actions remove power before a wire change.

| Message | Next action |
|---|---|
| `Qwiic button not found (optional, skipping).` | Recheck the Qwiic Button. The sketch continues. Unplug the adapter from the wall and disconnect USB before you change a wire. |
| `PneumaticSystem: PCA9685 not found on I2C addr 0x40 (header SDA GPIO 23 / SCL GPIO 22).` | Stop. Unplug the adapter from the wall and disconnect USB. Recheck the Qwiic-to-jumper cable from the MicroPressure sensor: black to GND, red to VCC, blue to SDA, yellow to SCL. |
| `PneumaticSystem: MPRLS pressure sensor not found on Qwiic bus.` | Stop. Unplug the adapter from the wall and disconnect USB. Recheck the MicroPressure sensor on the Qwiic cables. |
| `PneumaticSystem: hardware initialization failed; actuation disabled. Check the selected hardware profile, supplies and I2C devices.` | Stop. The sketch does not continue. Unplug the adapter from the wall, disconnect USB, then recheck the Qwiic cables and the sensor-to-PCA9685 breakout cable. |

**Check:**

- [ ] Serial Monitor showed `RheoBoardOTS initialized. Send rheo/api for supported commands.`
- [ ] The monitor does not show `PneumaticSystem: hardware initialization failed; actuation disabled. Check the selected hardware profile, supplies and I2C devices.`
- [ ] USB is connected and the adapter is unplugged from the wall

When this startup check passes, return to [Assembly Step 07: Check power and idle behavior](Assembly-instructions#first-power-on). Leave USB connected. Leave the adapter unplugged from the wall.

<a id="first-rep-test"></a>

## First REP test

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/assembly/06-rep-log.png?v=97cccff1f5c2" alt="REP output-format reference, not a captured run: #REP_START, default phase marks, #REP_SAMPLES with a positive count, and #REP_END. Numeric values vary." width="800">

1. Complete [Assembly Step 07: Check power and idle behavior](Assembly-instructions#first-power-on) first. Continue with USB and 12 V connected. Use the [firmware defaults](#defaults).
2. Set Serial Monitor to **115200 baud** and Newline, Carriage return, or Both NL & CR. Send `REP`; **this operates the pumps and valve**.
3. After the REP finishes, check the four highlighted parts of the log. `<ms>` and `<count>` in the image stand for numbers in your output.
4. After `#REP_END`, **unplug the adapter, then disconnect USB**. The valve remains full-on after REP until the sketch releases it; unplugging the adapter removes coil power.

<details>
<summary>REP log checks in text</summary>

| Output | Check |
|---|---|
| `#REP_START` | The REP log begins. |
| `#PH,<ms>,<phase>` | Phase marks are present; time is in milliseconds since REP started. |
| `#REP_SAMPLES,<count>` | Stored sample count is greater than zero. |
| `#REP_END` | The log is complete. |

The log prints after REP finishes. Pressure values go over BLE as `/rheo/sense/air`; USB does not show them or `#S` lines for REP.

</details>

If a required line is missing or the count is zero, unplug the adapter and disconnect USB before inspecting wiring. Return to the [DIY startup check](#diy-startup-check).

- [ ] All four log checks pass; adapter and USB are disconnected

This checks controller completion and a stored sample count. It does not verify tubing connections, actuator operation, or pressure accuracy, and it is not a calibration.

Return to [Assembly Step 08: Run one REP and finish](Assembly-instructions#run-one-rep-and-finish) to finish.

<a id="i2c-addresses"></a>

## DIY I2C addresses

| Board | I2C address |
|---|---|
| SparkFun ESP32 Thing Plus | Qwiic host. SDA GPIO 23, SCL GPIO 22. |
| SparkFun Qwiic Button | `0x6F` |
| SparkFun Qwiic MicroPressure | `0x18` |
| Adafruit PCA9685, product 815 | `0x40` |

Two Qwiic cables connect the ESP32, button, and sensor. A Qwiic-to-jumper cable connects the sensor’s spare port to PCA9685 GND, VCC (3.3 V), SDA, and SCL. All three devices share the ESP32 I2C bus (SDA GPIO 23, SCL GPIO 22). V+ and OE stay open. Product 815 has 220 ohm resistors in series with its outputs.

| Channel | Drives | Load |
|---|---|---|
| 8 | Right L298N ENA | Valve, OUT1/OUT2, full-on / full-off |
| 9 | Right L298N ENB | PUMP2, OUT3/OUT4, PWM |
| 10 | Left L298N ENA | PUMP1, OUT1/OUT2, PWM |
| 11 | nothing | Not wired. Parked full-off. |

## REP timing

A REP runs wait, then retract, then extrude, then relax, inside a 1200 ms window (`REP_TIME` in `RheoSystem.h`). Factory times are 250 ms, 250 ms, and 250 ms, each pump at 100%. Ramp time is 0.

At boot the sketch parks the valve full-off after the channel 8 pulse. `stopRep` leaves the valve as it is. A finished REP leaves channel 8 full-on until `/system/off` or a BLE disconnect releases it.

Serial `REP` runs one REP. The BLE address for one REP is `/rheo/rep`. The BLE address for three REPs is `/rheo/rep/triad`.

The default interval is 500 ms (`REP_INTERVAL_MS`). In a triad, that value is the gap after one REP finishes, before the next REP starts.

<a id="after-the-first-measurement"></a>

## Other controller commands

These commands run the pumps or the valve.

The serial parser treats a newline or a carriage return as the end of a command. In Serial Monitor, set the line ending to Newline, Carriage return, or Both NL & CR.

| Command | Where | Effect |
|---|---|---|
| `REP` | USB serial | One REP. This runs the pumps. |
| `STOP` | USB serial | Abort a REP, a bubble, or a pump test. |
| `PUMP1 <pct>` | USB serial | Run PUMP1 until `STOP`. Prints `#S` lines. |
| `PUMP2 <pct>` | USB serial | Run PUMP2 until `STOP`. Prints `#S` lines. |
| `VALVE ON` | USB serial | Channel 8 full-on. Plastic pole, pressure. |
| `VALVE OFF` | USB serial | Channel 8 full-off. Metal pole, vacuum. |
| `/rheo/rep` | BLE | One REP. |
| `/rheo/rep/triad` | BLE | Three REPs. |
| `/rheo/bubble` | BLE | One 50 ms / 10% blow, then 200 ms capture. |
| `/rheo/stop` | BLE | Abort the REP or bubble and cancel the triad. |
| One click | Qwiic Button | One REP. |
| Two clicks | Qwiic Button | Latch the vacuum pump. Two clicks again release it. |
| Hold | Qwiic Button | Momentary pressure until you release. |

<a id="defaults"></a>

## Defaults

These values are held in RAM. They reset when power is removed.

| Setting | BLE address | Default |
|---|---|---|
| Pull power | `/rheo/rep/pull/power` | 100% |
| Pull time | `/rheo/rep/pull/time` | 250 ms |
| Push delay | `/rheo/rep/push/delay` | 0 ms |
| Push power | `/rheo/rep/push/power` | 100% |
| Push time | `/rheo/rep/push/time` | 250 ms |
| Push ramp start | `/rheo/rep/push/ramp/start` | 0% |
| Push ramp time | `/rheo/rep/push/ramp/time` | 0 ms |
| Baseline time | `/rheo/rep/baseline/time` | 250 ms |
| Interval | `/rheo/rep/interval` | 500 ms after a REP finishes |
| Sample period | `/rheo/sense/rate` | 10 ms |

Push power of 100% is the sketch default. On the DIY panel it is not a confirmed voltage at the pump.

When you read or set one of these over BLE, Serial Monitor prints the address and the value, for example `/rheo/rep/pull/power=100`.

`/db/save` is sent when a REP recording ends. It does not save these settings.

A REP sends pressure over BLE as `/rheo/sense/air`, in pascals, one sample every 18 ms. USB does not print those samples. After the REP, USB prints `#REP_START`, then `#PH,<ms>,<phase>` lines, then `#REP_SAMPLES,<count>`, then `#REP_END`. `#S,<ms>,<Pa>` is printed during `PUMP1` and `PUMP2` bench tests, not during `REP`.
