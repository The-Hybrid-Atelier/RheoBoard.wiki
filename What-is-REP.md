A REP (retraction-extrusion pulse) is the measurement RheoBoard runs.

The board draws a sample into a tube, then pushes it back out. One pump pulls. The valve switches. The other pump pushes. A pressure sensor on the air line records the trace. The shape of that trace is a short record of how the material flows.

## Equation

The air in the line follows \(PV = nRT\). \(P\) is the pressure the sensor reads, \(V\) is volume, \(n\) is the amount of gas, \(R\) is the gas constant, and \(T\) is temperature.

<img src="images/rep-sensing-method.jpg" width="720" alt="Sensing method. A pneumatic actuator retracts and extrudes. An air pressure sensor is on the line. The diagram marks PV = nRT.">

*How a REP works. The diagram marks \(PV = nRT\).*

## How a REP looks

A REP measures how a material responds to a brief pull and push. The pressure trace follows three phases: retraction, extrusion, and stabilization.

<img src="images/rep-how-a-rep-looks.jpg" width="720" alt="Pressure versus time from 0 to 1200 ms. Retraction, extrusion, and stabilization are shaded. Peak vacuum and peak pressure are marked. Red dots are pressure-and-time features. Blue bars are period features. Schematic, not measured.">

*Pressure trace from 0 to 1200 ms. Peak vacuum in retraction, peak pressure in extrusion, then stabilization. Schematic, not measured.*

## Setup

RheoBoard uses two pumps and a switching valve to draw a sample into a tube and push it back out. A sensor on the air line records the pressure throughout the cycle.

<img src="images/rep-bench.jpg" width="720" alt="Bench with the probe, actuator, and sensor. The airtube probe retracts and extrudes a sample. A 1–2 second routine captures air pressure.">

*Bench with the probe, actuator, and sensor.*

## Firmware

A REP is the Programmable Air command `d`. Programmable Air waits 250 ms, runs the pull pump at 100% for 250 ms, then the push pump at 100% for 250 ms, and then turns both pumps off. The recording lasts 1200 ms and then stops.

**Next:** [Build options](Build-options).

License: CC BY-SA 4.0 — see [Certification](Certification).
