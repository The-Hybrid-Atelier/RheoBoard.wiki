The current DIY hardware is the flat 3D-printed panel. The CAD design is [`RheoBoardOTS_CAD`](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/BuildYourOwn/RheoBoardOTS/cad/RheoBoardOTS_CAD): layout drawings, plates to print, the other parts to print, and a tray for each electronics board. The GL45 cap and tube are on [Sensing Setup](Sensing-Setup). Print files and previews for the panel are on [Parts to 3D print](Parts-to-3D-print).

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/rheoboardots-labeled-overview.png?v=b43b52849bda" width="720" alt="Labeled RheoBoardOTS panel overview">

RheoBoardOTS panel. Wiring and tubing hidden for clarity.

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/panel/assembly-open.jpg" width="720" alt="RheoBoardOTS enclosure with the lid off">

Enclosure concept with the lid off.

RheoBoardOTS - DIY uses two air pumps, one valve, an ESP32 with BLE, a PCA9685, and a Qwiic MicroPressure sensor. On command, it runs a REP ([What is REP?](What-is-REP)) and streams the pressure trace.

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/rheoboardots-built-panel.jpg" width="720" alt="Built RheoBoardOTS panel with the ESP32, two L298N modules, PCA9685, MicroPressure sensor, Qwiic button, pumps, and valve">

Current built panel. This photo is not the wiring diagram.

This route finishes with the panel assembled, the firmware started, and one pressure reading in USB Serial Monitor.

1. Buy the parts on [Parts to buy](Parts-to-buy).
2. Print the parts on [Parts to 3D print](Parts-to-3D-print).
3. Mount, wire, and check the panel on [Assembly instructions](Assembly-instructions).

**Next:** [Parts to buy](Parts-to-buy).
