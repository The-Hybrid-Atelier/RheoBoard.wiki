## Print these

[`RheoBoardOTS_CAD`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/BuildYourOwn/RheoBoardOTS/cad/RheoBoardOTS_CAD) is the CAD design for RheoBoardOTS. It has a layout drawing, the parts to print, and a tray for each electronics board. [`Sensing Setup`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/Sensing%20Setup) is the CAD design for the sensing setup, using a GL45 bottle and a tube. A slicer opens the STL files. Copy count, orientation, supports, and material are not stated.

### Layout

Two drawings. Each drawing is one way to place the pumps, the valve, the drivers, and the boards. The text on each drawing says the footprint model is from a handoff and that physical fit is unverified.

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/cad/ots/plate_one_L298N_top.png" width="720" alt="Top layout drawing of the one-L298N plate, 190 by 214 by 3 mm">

One L298N. The drawing labels this plate 190 × 214 × 3 mm. The printable mesh is [`part_01_large_one_L298N.stl`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/RheoBoardOTS/cad/RheoBoardOTS_CAD/part_01_large_one_L298N.stl).

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/cad/ots/plate_two_L298N_top.png" width="720" alt="Top layout drawing of the two-L298N plate, 218 by 208 by 3 mm">

Two L298N modules. The drawing labels this plate 218 × 208 × 3 mm. The printable mesh is [`part_01_large_two_L298N.stl`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/RheoBoardOTS/cad/RheoBoardOTS_CAD/part_01_large_two_L298N.stl).

### Parts to print

| Preview | File | Mesh size (mm) | What it is |
|---|---|---|---|
| <img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/cad/ots/plate_one_L298N_top.png" width="220" alt="One-L298N plate layout"> | [`part_01_large_one_L298N.stl`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/RheoBoardOTS/cad/RheoBoardOTS_CAD/part_01_large_one_L298N.stl) | 190 × 214 × 3 | Plate for the one-L298N layout |
| <img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/cad/ots/plate_two_L298N_top.png" width="220" alt="Two-L298N plate layout"> | [`part_01_large_two_L298N.stl`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/RheoBoardOTS/cad/RheoBoardOTS_CAD/part_01_large_two_L298N.stl) | 218 × 208 × 3 | Plate for the two-L298N layout |
| <img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/cad/ots/pump_holder1.png" width="220" alt="CAD view of pump holder 1"> | [`pump_holder1.stl`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/RheoBoardOTS/cad/RheoBoardOTS_CAD/pump_holder1.stl) | 46.2 × 45 × 48 | Pump holder |
| <img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/cad/ots/pump_holder2.png" width="220" alt="CAD view of pump holder 2"> | [`pump_holder2.stl`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/RheoBoardOTS/cad/RheoBoardOTS_CAD/pump_holder2.stl) | 46.2 × 45 × 48 | Pump holder. Same bounding box as `pump_holder1.stl`. The meshes are not the same file. |
| <img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/cad/ots/valve_bracket.png" width="220" alt="CAD view of the valve bracket"> | [`valve_bracket.stl`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/RheoBoardOTS/cad/RheoBoardOTS_CAD/valve_bracket.stl) | 45 × 12 × 17.5 | Valve bracket. [`part_03_valve_bracket_1.stl`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/RheoBoardOTS/cad/RheoBoardOTS_CAD/part_03_valve_bracket_1.stl) is the same mesh. |

### Trays

One tray for each electronics board.

| Preview | File | Mesh size (mm) | Board |
|---|---|---|---|
| <img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/cad/ots/ESP32_ThingPlus_tray.png" width="220" alt="CAD view of the ESP32 Thing Plus tray"> | [`ESP32_ThingPlus_tray.stl`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/RheoBoardOTS/cad/RheoBoardOTS_CAD/ESP32_ThingPlus_tray.stl) | 67.2 × 44.1 × 5 | ESP32 Thing Plus |
| <img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/cad/ots/L298N_tray.png" width="220" alt="CAD view of the L298N tray"> | [`L298N_tray.stl`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/RheoBoardOTS/cad/RheoBoardOTS_CAD/L298N_tray.stl) | 62 × 50 × 5 | L298N |
| <img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/cad/ots/MicroPressure_tray.png" width="220" alt="CAD view of the MicroPressure tray"> | [`MicroPressure_tray.stl`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/RheoBoardOTS/cad/RheoBoardOTS_CAD/MicroPressure_tray.stl) | 44.4 × 32.4 × 5 | Qwiic MicroPressure |
| <img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/cad/ots/PCA9685_ServoDriver_tray.png" width="220" alt="CAD view of the PCA9685 tray"> | [`PCA9685_ServoDriver_tray.stl`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/RheoBoardOTS/cad/RheoBoardOTS_CAD/PCA9685_ServoDriver_tray.stl) | 69.2 × 44.4 × 5 | PCA9685 servo driver |

Mesh sizes are the bounding box of the STL. On each tray, one side of that box is 5 mm. Physical fit is not confirmed.

### Sensing setup

[`Sensing Setup`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/Sensing%20Setup) is the CAD design for the sensing setup. It uses a GL45 bottle and a tube.

| Preview | File | Mesh size (mm) | What it is |
|---|---|---|---|
| <img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/cad/sensing/cap_non.png" width="220" alt="CAD view of cap_non"> | [`cap_non.stl`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/Sensing%20Setup/cap_non.stl) | 50 × 50 × 25 | Cap |
| <img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/cad/sensing/cap_easier_thread_fit.png" width="220" alt="CAD view of the easier-thread cap"> | [`cap_easier_thread_fit.stl`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/Sensing%20Setup/cap_easier_thread_fit.stl) | 53.8 × 53.8 × 30 | Cap |
| <img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/cad/sensing/tube_100mm.png" width="220" alt="CAD view of the 100 mm tube"> | [`tube_100mm.stl`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/Sensing%20Setup/tube_100mm.stl) | 100 × 9 × 7.8 | Tube |
| <img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/cad/sensing/tube_100mm_barbed.png" width="220" alt="CAD view of the barbed 100 mm tube"> | [`tube_100mm_barbed.stl`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/Sensing%20Setup/tube_100mm_barbed.stl) | 100 × 9 × 7.8 | Tube, barbed |
| <img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/cad/sensing/hose_connector_3mm_tubing.png" width="220" alt="CAD view of the 3 mm hose connector"> | [`hose_connector_3mm_tubing.stl`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/Sensing%20Setup/hose_connector_3mm_tubing.stl) | 18.6 × 9 × 7.8 | Hose connector for 3 mm tubing |

[Assembly instructions](Assembly-instructions) do not include a sample-measurement procedure.

<a id="probe"></a>

### Earlier concept

The pictures below are the earlier enclosure concept, not the plates above.

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/panel/panel-annotated.jpg" width="480" alt="Annotated photo of the earlier flat panel">

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/panel/assembly-open.jpg" width="560" alt="Earlier concept drawing with the lid off">

## Notice

- Printed parts are not medical-grade.
- They are not pressure-rated or food-safe.

**Next:** [Assembly instructions](Assembly-instructions).
