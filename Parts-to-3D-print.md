## Print these

Panel sizes and likely roles are listed below. The sensing tube is listed below. The files are in `BuildYourOwn/cad/`.

### Panel

Print the flat panel in PLA on a 3D printer. A slicer opens the STEP files
directly. There are no STL or slicer project files for these parts yet. Files are in
[`part`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/BuildYourOwn/cad/encloser/part).

<img src="img/panel/panel-annotated.jpg" width="480" alt="3D-printed panel">

| Preview | File | Approx. size (mm) | Likely role |
|---|---|---|---|
| <img src="img/cad/base_panel.jpg" width="160" alt="Base panel"> | [`base_panel.STEP`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/cad/encloser/part/base_panel.STEP) | 170 × 170 × 4 | Base panel, with 4 mm holes |
| <img src="img/cad/pump_holder.jpg" width="160" alt="Pump holder"> | [`pump_holder.STEP`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/cad/encloser/part/pump_holder.STEP) | 42.5 × 45 × 81 | Pump holder |
| <img src="img/cad/valve_bracket.jpg" width="160" alt="Valve bracket"> | [`valve_bracket.STEP`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/cad/encloser/part/valve_bracket.STEP) | 45 × 12 × 15 | Small bracket, likely for the valve |

<img src="img/panel/assembly-open-closed.jpg" width="640" alt="Assembly with the lid off and the lid on">

[`Concept_v2.STEP`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/cad/encloser/Concept_v2.STEP)
is the full assembly, including the purchased components.

### Sensing tube

Use the tube for sensing. Import at 100% scale. STL dimensions are in millimetres.

| Preview | File | Approx. size | What it is |
|---|---|---|---|
| <img src="img/cad/sensing_tube.jpg" width="160" alt="Sensing tube"> | [`sensing_tube.stl`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/cad/connector/sensing_tube.stl) | 12 mm diameter × 113.2 mm tall | Hanging sensing tube with an internal flow passage and a male luer-lock. Editable source: [`sensing_tube.scad`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/cad/connector/sensing_tube.scad). The luer is intended to mate with a Value Plastics FTLLB220-6005 female luer-thread panel-mount fitting. |
| <img src="img/cad/connector_small.jpg" width="160" alt="Small connector"> | [`connector_small.stl`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/cad/connector/connector_small.stl) | 6.35 × 7.33 × 15.54 mm | Small connector used with the sensing tube. |

Check the thread, luer, tubing, and airflow before use.

### Probe

TODO: 3D-printed probe for GL45, including the GL45 bottle.

## Notice

- Printed parts are not medical-grade.
- They are not pressure-rated or food-safe.

**Next:** [Assembly instructions](Assembly-instructions).
