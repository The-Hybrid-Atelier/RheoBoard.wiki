<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/panel/panel-annotated.jpg" width="480" alt="Annotated photo of the RheoBoardOTS panel">

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/panel/assembly-open.jpg" width="560" alt="Drawing of the enclosure with the lid off">

The annotated photo is the RheoBoardOTS panel. The drawing shows the enclosure with the lid off.

## Print these

[`RheoBoardOTS_CAD`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/BuildYourOwn/RheoBoardOTS/cad/RheoBoardOTS_CAD) is the CAD design for RheoBoardOTS. It has layout drawings, plates to print, the other parts to print, and a tray for each electronics board. [`Sensing Setup`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/Sensing%20Setup) is the CAD design for the sensing setup, using a GL45 bottle and a tube. A slicer opens the STL files. Copy count, orientation, supports, and material are not stated.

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

### Sensing setup

This is the 3D-printed GL45 cap and the tube for that cap, used with a GL45 bottle. The bottle is not a printed part. The CAD is in [`Sensing Setup`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/Sensing%20Setup): caps in `caps/`, tubes in `tubes/`, the photo in `images/`, and the DURAN catalog in [`references/DURAN_Caps_and_Connection_Systems.pdf`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/Sensing%20Setup/references/DURAN_Caps_and_Connection_Systems.pdf). That catalog stays under the publisher's terms.

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/sensing/gl45-cap-and-tube.jpg" width="720" alt="Printed GL45 cap and tube on a GL45 bottle, side view on the left and top view on the right">

The printed cap and tube on a GL45 bottle. On the left, the tube passes through the cap and hangs in the bottle. On the right, the top of the cap has one threaded hole and the tube fitting.

| Preview | File | Mesh size (mm) | What it is |
|---|---|---|---|
| <img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/cad/sensing/cap_easier_thread_fit.png" width="220" alt="CAD view of the easier-thread cap"> | [`cap_easier_thread_fit.stl`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/Sensing%20Setup/caps/cap_easier_thread_fit.stl) | 53.8 × 53.8 × 30 | Cap |
| <img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/cad/sensing/tube_100mm.png" width="220" alt="CAD view of the 100 mm tube"> | [`tube_100mm.stl`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/Sensing%20Setup/tubes/tube_100mm.stl) | 100 × 9 × 7.8 | Tube |
| <img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/cad/sensing/hose_connector_3mm_tubing.png" width="220" alt="CAD view of the 3 mm hose connector"> | [`hose_connector_3mm_tubing.stl`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/Sensing%20Setup/tubes/hose_connector_3mm_tubing.stl) | 18.6 × 9 × 7.8 | Hose connector for 3 mm tubing |

[Assembly instructions](Assembly-instructions) do not include a sample-measurement procedure.

Earlier Inventor STEP files are in [`oldver`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/Sensing%20Setup/oldver): [`nap.stp`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/Sensing%20Setup/oldver/nap.stp) and [`lap.stp`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/Sensing%20Setup/oldver/lap.stp). `lap.stp` includes the `nap` part and `part7ver2`. They are not the current print files.

<a id="probe"></a>

## Notice

- Printed parts are not medical-grade.
- They are not pressure-rated or food-safe.

**Next:** [Assembly instructions](Assembly-instructions).
