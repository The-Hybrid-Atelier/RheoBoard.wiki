A REP (retraction-extrusion pulse) is the measurement RheoBoard runs.

The board draws a sample into a tube, then pushes it back out. One pump pulls. The valve switches. The other pump pushes. A pressure sensor on the air line records the trace. The shape of that trace is a short record of how the material flows.

<img src="images/rep-sensing-method.jpg" width="720" alt="Sensing method: pneumatic actuator, F retraction and F extrusion, air pressure sensor, PV = nRT, a fluid segment, and a beaker with retraction, extrusion, and a pneumatic controller">

*Sensing method.*

<img src="images/rep-pressure-trace.jpg" width="720" alt="Pressure versus time in milliseconds, with retraction, extrusion, and stabilization, out to 1500 ms">

*Pressure trace over the REP window.*

<img src="images/rep-bench.jpg" width="720" alt="Bench with the airtube probe that retracts and extrudes the sample, a 1–2 second sensing routine that captures air pressure, cyclic sensing, an off-the-shelf pneumatic actuator, and an air pressure sensor">

*Bench with the probe, actuator, and sensor.*

In the shared firmware, a REP runs `BASELINE → RETRACT → EXTRUDE → RELAX` in a fixed 1500 ms window. That timing is in [`code/firmware/README.md`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/code/firmware/README.md).

**Next:** [Build options](Build-options).
