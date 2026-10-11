A REP (retraction-extrusion pulse) is the measurement RheoBoard runs.

The board draws a sample into a tube, then pushes it back out. One pump pulls. The valve switches. The other pump pushes. A pressure sensor on the air line records the trace. The shape of that trace is a short record of how the material flows.

## Reading the trace

Retraction draws the sample into the tube. Extrusion pushes it back out. The trace is the air pressure recorded through both moves.

In the RheoMap paper, retraction runs the vacuum motor at 100% power (2 L/min) and samples pressure for 250 ms. Extrusion then runs the pump motor at 100% power (2 L/min) and samples for 250 ms. Readings are taken at 20 samples per second, and the pass takes about 1000 ms. A pulse is the stretch of that record that leaves a running-average baseline and returns to it. On that instrument, a 10-bit reading from 490 to 510 is equilibrium, the line at atmospheric pressure. During retraction the pressure falls until the drop is large enough to pull material into the tube. That low point is the retraction minimum, and the pressure rises as the material moves farther in. Extrusion shows two drops: a shorter one while the material leaves the tube, and a sharper one as the line returns to equilibrium. The paper keeps 12 features from each pulse. It describes that set as the sensor-value ranges and the time periods of the baseline, retraction, extrusion, and equilibrium phases. The pressure chart on this page marks the pressure-and-time points and the period bars from that trace.

On this board the pump-driven window is the 1500 ms sequence in the firmware note below. The IEEE Sensors paper sets each trace against p0, the mean pressure of the baseline phase. The peak vacuum, Δpr, is the minimum of (p − p0) in the retract phase. The peak extrusion pressure, Δpe, is the maximum in the extrude phase. τ is the time constant of a single-exponential fit to the relax phase.

While the extrude pump is on, the drive u at time t after pump-on follows

```text
u(t) = u0 + (umax − u0) · t / Tr    when t < Tr
u(t) = umax                         when t ≥ Tr
```

The defaults in that paper are u0 = 40%, umax = 100%, and Tr = 300 ms. A command of u percent is sent as the duty cycle ⌊255u/100⌋.

The pressure trace below marks Δpr at the retraction low point, Δpe at the extrusion high point, and decay, τ on the settling side. The phase lengths on that figure are schematic, not measured.

For a set of pulses from one material, the RheoMap paper compares the pulses with their mean pulse, written m̂. With t samples in the sum,

```text
MSE(m) = (1/t) × Σ from i = 1 to t of (m_i − m̂_i)²
PSNR(m) = 20 × log10( max(m) / √MSE(m) )
```

MSE(m) is the average squared gap between the pulses and the mean pulse. PSNR(m) is that gap in decibels. max(m) is the maximum intensity of the signal.

<img src="images/rep-sensing-and-bench.jpg" width="720" alt="Sensing method on the left and the bench photo on the right. The diagram shows a pneumatic actuator, F retraction and F extrusion, an air pressure sensor, PV = nRT, a fluid segment, and a beaker with retraction, extrusion, and a pneumatic controller. The photo shows the airtube probe that retracts and extrudes the sample, a 1–2 second sensing routine that captures air pressure, cyclic sensing, an off-the-shelf pneumatic actuator, and an air pressure sensor">

*Sensing method.*

*Bench with the probe, actuator, and sensor.*

<img src="images/rep-pressure-trace.jpg" width="720" alt="Pressure versus time from 0 to 1500 ms, with retraction, extrusion, and stabilization. Δpr marks the retraction low point, Δpe the extrusion peak, and decay τ the settling side. The phase lengths are labeled schematic, not measured.">

*Pressure trace over the REP window.*

In the shared firmware, a REP runs `BASELINE → RETRACT → EXTRUDE → RELAX` in a fixed 1500 ms window. That timing is in [`code/firmware/README.md`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/code/firmware/README.md).

**Next:** [Build options](Build-options).
