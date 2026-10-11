A REP (retraction-extrusion pulse) is the measurement RheoBoard runs.

The board draws a sample into a tube, then pushes it back out. One pump pulls. The valve switches. The other pump pushes. A pressure sensor on the air line records the trace. The shape of that trace is a short record of how the material flows.

## Pressure trace

A **REP (retraction–extrusion pulse)** measures how a material responds to a brief pull and push. The pressure trace follows three phases: **retraction**, **extrusion**, and **stabilization**.

<img src="images/rep-combined.png" width="720" alt="Pressure versus time. Retraction, extrusion, and stabilization are shaded. Peak vacuum and peak pressure are marked. Red dots are pressure-and-time features. Blue bars are period features. Schematic, not measured.">

*Pressure trace. Peak vacuum in retraction, peak pressure in extrusion, then stabilization. Schematic, not measured.*

## Setup

RheoBoard uses two pumps and a switching valve to draw a sample into a tube and push it back out. A sensor on the air line records the pressure throughout the cycle. The diagram and bench setup below show how these parts work together.

<img src="images/rep-sensing-and-bench.jpg" width="720" alt="Sensing method on the left and the bench photo on the right. The diagram shows a pneumatic actuator, retraction and extrusion, an air pressure sensor, and PV = nRT. The photo shows the airtube probe, a 1–2 second sensing routine, cyclic sensing, an off-the-shelf pneumatic actuator, and an air pressure sensor.">

*Sensing method on the left. Bench with the probe, actuator, and sensor on the right.*

## Pump drive

Both pumps run at full drive. While a pump is on, for the 250 ms it runs,

```math
u(t) = 100
```

The pull pump runs first. The push pump runs next, for its own 250 ms. A command of u percent is sent as the duty cycle ⌊255u/100⌋.

## Firmware

A REP is the Programmable Air command `d`. Programmable Air waits 250 ms, runs the pull pump at 100% for 250 ms, then the push pump at 100% for 250 ms, and then turns both pumps off. The recording lasts 1200 ms and then stops.

**Next:** [Build options](Build-options).

License: CC BY-SA 4.0 — see [Certification](Certification).
