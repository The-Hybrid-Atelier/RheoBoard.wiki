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

## Extrude drive

While the extrude pump is on, the drive u at time t after the pump turns on follows

```math
u(t) =
\begin{cases}
u_0 + (u_{\max} - u_0) \cdot \frac{t}{T_r} & \text{when } t < T_r \\
u_{\max} & \text{when } t \geq T_r
\end{cases}
```

The defaults are u0 = 40%, umax = 100%, and Tr = 300 ms. A command of u percent is sent as the duty cycle ⌊255u/100⌋.

## Comparing pulses

For a set of pulses from one material, each pulse is compared with the mean pulse, written m̂. With t samples in the sum,

```math
\begin{aligned}
\mathrm{MSE}(m) &= \frac{1}{t} \sum_{i=1}^{t} (m_i - \hat{m}_i)^2 \\[0.75em]
\mathrm{PSNR}(m) &= 20 \cdot \log_{10} \left( \frac{\max(m)}{\sqrt{\mathrm{MSE}(m)}} \right)
\end{aligned}
```

MSE(m) is the average squared gap between the pulses and the mean pulse. PSNR(m) is that gap in decibels. max(m) is the maximum intensity of the signal.

## Firmware

In the shared firmware, a REP runs `BASELINE → RETRACT → EXTRUDE → RELAX` in a fixed 1500 ms window. That timing is in [`code/firmware/README.md`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/code/firmware/README.md).

**Next:** [Build options](Build-options).

License: CC BY-SA 4.0 — see [Certification](Certification).
