<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/rheoboardots-labeled-overview.png?v=b43b52849bda" width="480" alt="Labeled overview of the RheoBoardOTS panel">

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/panel/assembly-open.jpg" width="560" alt="Drawing of the enclosure with the lid off">

The labeled overview shows the RheoBoardOTS panel with wiring and tubing hidden for clarity. The drawing shows the enclosure with the lid off.

## Print these

[`RheoBoardOTS_CAD`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/BuildYourOwn/RheoBoardOTS/cad/RheoBoardOTS_CAD) is the CAD design for RheoBoardOTS. It has layout drawings, plates to print, the other parts to print, and a tray for each electronics board. The GL45 cap and tube are on [Sensing Setup](Sensing-Setup). A slicer opens the STL files. Copy count, orientation, supports, and material are not stated.

### Layout

This drawing places the pumps, the valve, the drivers, and the boards. The plate to print is in [Plates to print](#plates-to-print).

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/cad/ots/plate_two_L298N_top.png" width="720" alt="Top layout drawing of the two-L298N plate, 218 by 208 by 3 mm">

Two L298N modules. This is the plate for this build, 218 × 208 × 3 mm. `part_01_large_one_L298N.stl` stays in the CAD folder. It is not the current layout.

### Plates to print

Print this plate.

| Preview | File | Mesh size (mm) | What it is |
|---|---|---|---|
| <img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/cad/ots/plate_two_L298N_top.png" width="280" alt="Top drawing of the two-L298N plate"> | [`part_01_large_two_L298N.stl`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/RheoBoardOTS/cad/RheoBoardOTS_CAD/part_01_large_two_L298N.stl) | 218 × 208 × 3 | Plate for this build |

### Parts to print

| Preview | File | Mesh size (mm) | What it is |
|---|---|---|---|
| <img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/cad/ots/pump_holder1.png" width="220" alt="CAD view of pump holder 1"> | [`pump_holder1.stl`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/RheoBoardOTS/cad/RheoBoardOTS_CAD/pump_holder1.stl) | 46.2 × 45 × 48 | Pump holder |
| <img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/cad/ots/valve_bracket.png" width="220" alt="CAD view of the valve bracket"> | [`valve_bracket.stl`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/RheoBoardOTS/cad/RheoBoardOTS_CAD/valve_bracket.stl) | 45 × 12 × 17.5 | Valve bracket. [`part_03_valve_bracket_1.stl`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/RheoBoardOTS/cad/RheoBoardOTS_CAD/part_03_valve_bracket_1.stl) is the same mesh. |

### Trays

One tray for each electronics board. Each picture is a CAD view of that board in its tray, with an angled view and a top view.

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/cad/ots/ESP32_ThingPlus_tray_with_module.png" width="720" alt="ESP32 Thing Plus seated in its tray, angled view and top view">

ESP32 Thing Plus. USB is at the end slot. The Qwiic connector and the battery JST are at the side gap. Print [`ESP32_ThingPlus_tray.stl`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/RheoBoardOTS/cad/RheoBoardOTS_CAD/ESP32_ThingPlus_tray.stl). Mesh size 67.2 × 44.1 × 5 mm.

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/cad/ots/L298N_tray_with_module.png" width="720" alt="L298N motor driver seated in its tray, angled view and top view">

L298N motor driver. The pocket is 45 × 45 mm, with side cutouts at the motor terminals. Print [`L298N_tray.stl`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/RheoBoardOTS/cad/RheoBoardOTS_CAD/L298N_tray.stl) twice. Mesh size 62 × 50 × 5 mm.

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/cad/ots/MicroPressure_tray_with_module.png" width="720" alt="SparkFun MicroPressure seated in its tray, angled view and top view">

SparkFun Qwiic MicroPressure. The Qwiic connectors line up with the two open edges. Print [`MicroPressure_tray.stl`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/RheoBoardOTS/cad/RheoBoardOTS_CAD/MicroPressure_tray.stl). Mesh size 44.4 × 32.4 × 5 mm.

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/cad/ots/PCA9685_ServoDriver_tray_with_module.png" width="720" alt="Adafruit PCA9685 servo driver seated in its tray, angled view and top view">

Adafruit PCA9685 servo driver. The terminal block lines up with the notch. The servo headers are on the opposite edge. Print [`PCA9685_ServoDriver_tray.stl`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/RheoBoardOTS/cad/RheoBoardOTS_CAD/PCA9685_ServoDriver_tray.stl). Mesh size 69.2 × 44.4 × 5 mm.

On each tray, one side of the mesh bounding box is 5 mm. These pictures are CAD views. There is no button-tray file. Seat the Qwiic button in the printed holder shown in the [built panel photo](https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/rheoboardots-built-panel.jpg).

<a id="probe"></a>

## Notice

- Printed parts are not medical-grade.
- They are not pressure-rated or food-safe.

**Next:** [Assembly instructions](Assembly-instructions).
