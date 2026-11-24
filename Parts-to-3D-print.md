Print these parts for **one current RheoBoardOTS DIY panel**, with two pumps, one valve, two L298N modules and one PCA9685 board. Use the quantities below with [Parts to buy](Parts-to-buy) and [Assembly instructions](Assembly-instructions).

## Print these

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/rheoboardots-labeled-overview.png?v=b43b52849bda" width="480" alt="Labeled overview of the RheoBoardOTS panel">

The overview shows the current flat panel with wiring and tubing hidden for clarity. The print list covers the plate, pump holders, valve bracket and electronics trays.

Download the STL files from [`RheoBoardOTS_CAD`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/BuildYourOwn/RheoBoardOTS/cad/RheoBoardOTS_CAD) and open them in your slicer. Quantities are **copies of each file for one panel**.

| Printed part | Qty | STL file |
|---|---|---|
| Two-L298N base plate | **1** | [`part_01_large_two_L298N.stl`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/RheoBoardOTS/cad/RheoBoardOTS_CAD/part_01_large_two_L298N.stl) |
| Pump holder | **2** | [`pump_holder1.stl`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/RheoBoardOTS/cad/RheoBoardOTS_CAD/pump_holder1.stl) |
| Valve bracket | **1** | [`valve_bracket.stl`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/RheoBoardOTS/cad/RheoBoardOTS_CAD/valve_bracket.stl) |
| ESP32 Thing Plus tray | **1** | [`ESP32_ThingPlus_tray.stl`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/RheoBoardOTS/cad/RheoBoardOTS_CAD/ESP32_ThingPlus_tray.stl) |
| L298N driver tray | **2** | [`L298N_tray.stl`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/RheoBoardOTS/cad/RheoBoardOTS_CAD/L298N_tray.stl) |
| MicroPressure sensor tray | **1** | [`MicroPressure_tray.stl`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/RheoBoardOTS/cad/RheoBoardOTS_CAD/MicroPressure_tray.stl) |
| PCA9685 driver tray | **1** | [`PCA9685_ServoDriver_tray.stl`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/RheoBoardOTS/cad/RheoBoardOTS_CAD/PCA9685_ServoDriver_tray.stl) |

**Total: 9 printed pieces from the seven files above.** The Qwiic Button holder is addressed below; the GL45 sensing parts are a separate set.

Use `pump_holder1.stl` twice, one for each pump. `pump_holder2.stl` remains in the CAD folder; it is not an additional required print in this list. `part_03_valve_bracket_1.stl` is an identical copy of `valve_bracket.stl`; print only one bracket in total.

### Qwiic Button holder

The [built panel photo](https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/rheoboardots-built-panel.jpg) shows **one Qwiic Button holder**. Its printable file is not included in the current CAD folder, so it is not part of the nine downloadable pieces above.

### Layout

This drawing places the pumps, the valve, the drivers, and the boards. The plate to print is in [Plates to print](#plates-to-print).

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/cad/ots/plate_two_L298N_top.png" width="720" alt="Top layout drawing of the two-L298N plate, 218 by 208 by 3 mm">

Two L298N modules. This is the plate for this build, 218 × 208 × 3 mm. `part_01_large_one_L298N.stl` stays in the CAD folder. It is not the current layout.

### Plates to print

Print **1 copy** of the two-L298N plate below. The one-L298N plate is not used for this build.

| Preview | File | Qty | Mesh size (mm) | What it is |
|---|---|---|---|---|
| <img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/cad/ots/plate_two_L298N_top.png" width="280" alt="Top drawing of the two-L298N plate"> | [`part_01_large_two_L298N.stl`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/RheoBoardOTS/cad/RheoBoardOTS_CAD/part_01_large_two_L298N.stl) | **1** | 218 × 208 × 3 | Plate for this build |

### Parts to print

| Preview | File | Qty | Mesh size (mm) | What it is |
|---|---|---|---|---|
| <img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/cad/ots/pump_holder1.png" width="220" alt="CAD view of pump holder 1"> | [`pump_holder1.stl`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/RheoBoardOTS/cad/RheoBoardOTS_CAD/pump_holder1.stl) | **2** | 46.2 × 45 × 48 | Pump holder |
| <img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/cad/ots/valve_bracket.png" width="220" alt="CAD view of the valve bracket"> | [`valve_bracket.stl`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/RheoBoardOTS/cad/RheoBoardOTS_CAD/valve_bracket.stl) | **1** | 45 × 12 × 17.5 | Valve bracket. [`part_03_valve_bracket_1.stl`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/RheoBoardOTS/cad/RheoBoardOTS_CAD/part_03_valve_bracket_1.stl) is the same mesh. |

### Trays

The photographed DIY panel uses **five electronics trays**: one ESP32 tray, two L298N trays, one MicroPressure tray and one PCA9685 tray.

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/cad/ots/ESP32_ThingPlus_tray_with_module.png" width="720" alt="ESP32 Thing Plus seated in its tray, angled view and top view">

ESP32 Thing Plus. USB is at the end slot. The Qwiic connector and the battery JST are at the side gap. Print **1 copy** of [`ESP32_ThingPlus_tray.stl`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/RheoBoardOTS/cad/RheoBoardOTS_CAD/ESP32_ThingPlus_tray.stl). Mesh size 67.2 × 44.1 × 5 mm.

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/cad/ots/L298N_tray_with_module.png" width="720" alt="L298N motor driver seated in its tray, angled view and top view">

L298N motor driver. The pocket is 45 × 45 mm, with side cutouts at the motor terminals. Print **2 copies** of [`L298N_tray.stl`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/RheoBoardOTS/cad/RheoBoardOTS_CAD/L298N_tray.stl), one for each driver. Mesh size 62 × 50 × 5 mm.

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/cad/ots/MicroPressure_tray_with_module.png" width="720" alt="SparkFun MicroPressure seated in its tray, angled view and top view">

SparkFun Qwiic MicroPressure. The Qwiic connectors line up with the two open edges. Print **1 copy** of [`MicroPressure_tray.stl`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/RheoBoardOTS/cad/RheoBoardOTS_CAD/MicroPressure_tray.stl). Mesh size 44.4 × 32.4 × 5 mm.

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/cad/ots/PCA9685_ServoDriver_tray_with_module.png" width="720" alt="Adafruit PCA9685 servo driver seated in its tray, angled view and top view">

Adafruit PCA9685 servo driver. The terminal block lines up with the notch. The servo headers are on the opposite edge. Print **1 copy** of [`PCA9685_ServoDriver_tray.stl`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/RheoBoardOTS/cad/RheoBoardOTS_CAD/PCA9685_ServoDriver_tray.stl). Mesh size 69.2 × 44.4 × 5 mm.

The tray dimensions above are mesh bounding-box sizes. Orient each tray with its flat underside on the build plate; the STL coordinate axes do not all use Z for tray thickness. Confirm the displayed size in millimetres before slicing.

#### Shared FA0520E valve holder

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/cad/ots/FA0520E_valve_holder_with_valve.png" width="720" alt="Angled and top views of a simplified FA0520E valve seated in the printed holder, with its white plastic head facing the open end">

RheoBoardOTS DIY and all RheoBoard PCB revisions share this holder. The four stops locate the metal frame, with the white plastic head at the open end. Print **1 copy per valve** of [`FA0520E-valve-holder.stl`](https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/main/mechanical/valve-holder/FA0520E-valve-holder.stl), flat side down at 100% scale in millimetres. Holder size 18.6 × 14.1 × 4 mm.

[Edit the SolidCraft 0.30.1 project](https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/main/mechanical/valve-holder/FA0520E-valve-holder.sc) · [Download the STEP model](https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/main/mechanical/valve-holder/FA0520E-valve-holder.step)

The photographed DIY panel uses the zip-tied valve bracket listed under [Parts to print](#parts-to-print).

### GL45 sensing parts

For **one GL45 bottle sensing setup**, print one of each file below. These three pieces are additional to the panel parts. Use the purchased GL45 bottle and air tubing listed on [Parts to buy](Parts-to-buy#sensing).

| Printed part | Qty | STL file |
|---|---|---|
| GL45 cap | **1** | [`cap_easier_thread_fit.stl`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/Sensing%20Setup/caps/cap_easier_thread_fit.stl) |
| 100 mm sensing tube | **1** | [`tube_100mm.stl`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/Sensing%20Setup/tubes/tube_100mm.stl) |
| Hose connector for 3 mm tubing | **1** | [`hose_connector_3mm_tubing.stl`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/Sensing%20Setup/tubes/hose_connector_3mm_tubing.stl) |

See [Sensing Setup](Sensing-Setup) for the previews and arrangement. Print this set when using that bottle setup; a different sample-container arrangement may use a different sensing tube.

### Before assembly

- Check the slicer’s copy counts against the tables above.
- Check that the 218 × 208 mm plate fits the printer’s usable bed area, including any brim.
- Clear the mounting holes, cable openings and tubing passages after printing.
- With all power disconnected, check each board in its tray and each pump or valve in its holder before wiring. Keep terminals, USB and Qwiic sockets accessible.
- Use the zip ties listed on [Parts to buy](Parts-to-buy#also-required-for-this-assembly) to secure the pumps and valve as shown in [Assembly Step 01](Assembly-instructions#step-01-mount-the-components).

<a id="probe"></a>

## Notice

- Printed parts are not medical-grade.
- They are not pressure-rated or food-safe.

**Next:** [Assembly instructions](Assembly-instructions).
