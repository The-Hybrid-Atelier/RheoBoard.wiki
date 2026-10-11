A REP (retraction-extrusion pulse) is the measurement RheoBoard runs.

The board draws a sample into a tube, then pushes it back out. One pump pulls. The valve switches. The other pump pushes. A pressure sensor on the air line records the trace. The shape of that trace is a short record of how the material flows.

## Reading the trace

Retraction draws the sample into the tube. Extrusion pushes it back out. The trace is the air pressure through both moves.

One routine takes about 1–2 seconds, as on the bench photo. The vacuum pump pulls at about 2 L/min for 250 ms. The other pump then pushes at the same flow for 250 ms.

Pressure falls until the drop is deep enough to draw the sample in. That low point is the retraction minimum on the chart, Δpr (peak vacuum). The pressure then rises as the sample moves farther into the tube, through extrusion, to Δpe (peak pressure). Decay, τ, brings the line back through stabilization. A pulse is that departure from rest and the return.

Red marks on the chart are the pressure points. Blue bars are how long each phase lasts. Twelve numbers describe each pulse: the pressure range and the duration of the baseline, the retraction, the extrusion, and the return to rest. The lengths drawn on the chart are schematic, not measured.

p0 is the average pressure during the baseline. Δpr is the lowest point below p0 while retracting. Δpe is the highest point above p0 while extruding. τ is how fast the pressure settles after the push. The phase times are in the firmware note at the bottom of this page.

While the extrude pump is on, the drive u at time t after the pump turns on follows

```math
u(t) =
\begin{cases}
u_0 + (u_{\max} - u_0) \cdot \frac{t}{T_r} & \text{when } t < T_r \\
u_{\max} & \text{when } t \geq T_r
\end{cases}
```

The defaults are u0 = 40%, umax = 100%, and Tr = 300 ms, the drive ramp noted along the bottom of the chart. A command of u percent is sent as the duty cycle ⌊255u/100⌋.

For a set of pulses from one material, each pulse is compared with the mean pulse, written m̂. With t samples in the sum,

```math
\begin{aligned}
\mathrm{MSE}(m) &= \frac{1}{t} \sum_{i=1}^{t} (m_i - \hat{m}_i)^2 \\[0.75em]
\mathrm{PSNR}(m) &= 20 \cdot \log_{10} \left( \frac{\max(m)}{\sqrt{\mathrm{MSE}(m)}} \right)
\end{aligned}
```

MSE(m) is the average squared gap between the pulses and the mean pulse. PSNR(m) is that gap in decibels. max(m) is the maximum intensity of the signal.

The first picture is the setup. The diagram on the left is the sensing method: the actuator retracts and extrudes, and the air-pressure sensor records the line. The photo on the right is the bench: the airtube probe in the sample, the actuator, and the sensor.

<img src="images/rep-sensing-and-bench.jpg" width="720" alt="Sensing method on the left and the bench photo on the right. The diagram shows a pneumatic actuator, retraction and extrusion, an air pressure sensor, and PV = nRT. The photo shows the airtube probe, a 1–2 second sensing routine, cyclic sensing, an off-the-shelf pneumatic actuator, and an air pressure sensor.">

*Sensing method on the left. Bench with the probe, actuator, and sensor on the right.*

The chart is the pressure trace. Δpr is the low point in retraction. Δpe is the high point in extrusion. Decay, τ, is the settling side.

<img src="images/rep-pressure-trace.jpg" width="720" alt="Pressure versus time, with retraction, extrusion, and stabilization. Δpr marks the retraction low point, Δpe the extrusion peak, and decay τ the settling side. The phase lengths are labeled schematic, not measured.">

*Pressure trace. Δpr at the retraction low point, Δpe at the extrusion peak, decay τ on the settling side.*

In the shared firmware, a REP runs `BASELINE → RETRACT → EXTRUDE → RELAX` in a fixed 1500 ms window. That timing is in [`code/firmware/README.md`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/code/firmware/README.md).

**Next:** [Build options](Build-options).

License: CC BY-SA 4.0 — see [Certification](Certification).
