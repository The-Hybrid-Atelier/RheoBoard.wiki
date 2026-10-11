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

The pull pump holds 54% for its whole 315 ms run.

The push pump starts lower and rises. While it is on, the drive u at time t after it turns on follows

```math
u(t) =
\begin{cases}
u_0 + (u_{\max} - u_0) \cdot \frac{t}{T_r} & \text{when } t < T_r \\
u_{\max} & \text{when } t \geq T_r
\end{cases}
```

u0 is 40%, umax is 100%, and Tr is 300 ms. After the ramp, the push holds 100% until its 345 ms run ends. A command of u percent is sent as the duty cycle ⌊255u/100⌋.

## Firmware

In the shared firmware, a REP runs `BASELINE → RETRACT → EXTRUDE → RELAX` in a fixed 1500 ms window. That timing is in [`code/firmware/README.md`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/code/firmware/README.md).

**Next:** [Build options](Build-options).

License: CC BY-SA 4.0 — see [Certification](Certification).
