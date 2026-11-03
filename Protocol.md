Record pressure during a controlled aspiration and dispensing cycle with [RheoPipette](RheoPipette). Use the same pipetting method and operating conditions when comparing recordings.

The **plunger** is the pipette's mechanical push button. The **Qwiic button** is the separate electronic button used to stop recording.

The diagrams below are instructional illustrations. Device geometry is simplified; software views and pressure graphics are conceptual, not screenshots or measured results.

## 1. Prepare the measurement

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/portable/protocol/01-prepare.png" width="1000" alt="Step 1: simplified RheoPipette identifying the plunger, volume setting, Qwiic button, sensor connection and disposable tip, beside a list of measurement conditions">

- Fit a clean, compatible tip securely. Check the adapter and sensor connections. Keep sample liquid out of the sensor connection.
- Select a volume within the pipette's operating range.
- Record the sample identity, temperature, volume setting, tip type, and pipetting method.
- Condition the tip consistently before recording. Pre-wetting depends on the liquid and method; three cycles are not a universal requirement. Eppendorf recommends at least five cycles for volatile liquids. Detergents may require compatible low-retention tips. See the [challenging-liquids poster](https://www.eppendorf.com/product-media/doc/en/336668/Liquid-Handling_Poster_Pipette_Multipette_Master-Your-Challenging-Liquids.pdf).
- Follow the laboratory's sample-handling and contamination-control procedures.

## 2. Choose the pipetting method

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/portable/protocol/02-method.png" width="1000" alt="Step 2: forward pipetting starts at the first plunger stop; reverse pipetting starts at the second stop and leaves excess liquid after delivery">

| Method | Before aspiration | During dispensing | Remaining liquid |
|---|---|---|---|
| **Forward** — usual starting method for aqueous samples | Press to the first stop | Press to the first stop, then perform a second-stop blow-out | Blow-out expels residual liquid; complete removal is not guaranteed |
| **Reverse** — often useful for viscous or foaming samples | Press to the second stop | Press only to the first stop | Excess liquid intentionally remains in the tip |

Reverse pipetting draws in more than the selected volume. Ensure the tip has sufficient capacity and liquid cannot reach the adapter's sensor connection.

## 3. Start recording

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/portable/protocol/03-start.png" width="1000" alt="Step 3: conceptual RheoData start-recording control and brief pressure baseline, with the pipette tip outside the liquid">

In the RheoData web app, start pressure recording and confirm that recording has begun. Hold the pipette still, with the tip outside the liquid and the plunger at rest, to capture a brief starting baseline.

## 4. Aspirate

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/portable/protocol/04-aspirate.png" width="1000" alt="Step 4: press and hold the selected stop before immersion, immerse the tip upright just below the surface, then release slowly to draw liquid up; pause before withdrawing">

With the tip outside the sample, press and hold the plunger at the stop required for the selected method.

Hold the pipette upright. Immerse the tip opening just below the sample surface, using the pipette manufacturer's recommended depth and keeping it clear of the vessel bottom.

Release the plunger slowly and smoothly to its resting position. Maintain thumb contact; do not let it snap upward. Keep the tip submerged briefly after release to allow liquid uptake to finish, then withdraw vertically.

## 5. Dispense using the selected method

### Forward pipetting

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/portable/protocol/05-forward.png" width="1000" alt="Step 5 forward: dispense slowly to the first stop against the receiver wall, continue to the second stop for blow-out, and hold the plunger down while withdrawing">

Place the tip against the receiving vessel's inner wall. Press smoothly to the first stop and allow liquid to flow out. Without releasing, continue gently to the second stop for the blow-out. Hold the plunger down while withdrawing the tip, then release it after the tip is clear.

### Reverse pipetting

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/portable/protocol/05-reverse.png" width="1000" alt="Step 5 reverse: dispense slowly to the first stop against the receiver wall, hold that stop while withdrawing, and leave excess liquid in the tip without blowing it into the receiver">

Place the tip against the receiving vessel's inner wall. Press smoothly to the first stop and allow liquid to flow out. Hold at that stop while withdrawing the tip. Do not blow out the remaining excess into the receiving vessel. Release the plunger after the tip is clear.

Avoid repeated pumping as a routine finishing action. It adds extra aspiration and dispensing events to the pressure trace.

## 6. Finish recording

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/portable/protocol/06-finish.png" width="1000" alt="Step 6: press the separate Qwiic button, confirm recording has stopped and the record is retained, then discard reverse-pipetting excess after recording">

Hold the pipette still briefly after the final movement to capture the settling pressure. Press the RheoPipette's **Qwiic button** to stop recording. Confirm in RheoData that recording has stopped and the record is retained.

For reverse pipetting, discard the remaining excess into an appropriate waste vessel **after recording has stopped**.

## 7. Review and repeat

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/portable/protocol/07-review.png" width="1000" alt="Step 7: identify baseline, aspiration, dispensing, forward-only blow-out and settling phases; match conditions and flag bubbles, leakage, interrupted motion or extra strokes">

Note bubbles, leakage, interrupted motion, unexpected retained liquid, or additional plunger strokes. Flag affected recordings for review.

For comparisons, keep the method, tip, volume setting, temperature, immersion depth, stroke durations, and pauses consistent. Record forward and reverse cycles as different methods, and identify forward blow-out as a separate phase.

This procedure records pressure; it does not by itself establish delivered-volume accuracy or viscosity. The modified RheoPipette assembly requires its own validation for those measurements.

## Technique references

- [Socorex Acura manual 815/825/835/855 operating instructions](https://www.socorex.com/images/Documents/LAB/Operating%20Instructions/Acura%20manual/Acura_manual_815_825_835_855_Operating_Instructions_EN_DE_FR.pdf): forward and reverse pipetting sequences and plunger stops.
- [Thermo Fisher Finnpipette F1 instructions](https://documents.thermofisher.com/TFS-Assets/LCD/manuals/F1%20IFU%201508980-08.pdf): controlled plunger movement, tip conditioning, and pipetting technique.
- [Eppendorf: Master Your Challenging Liquids](https://www.eppendorf.com/product-media/doc/en/336668/Liquid-Handling_Poster_Pipette_Multipette_Master-Your-Challenging-Liquids.pdf): liquid-specific technique and tip selection.
- [Eppendorf Application Note 376: ViscoTip — Optimized Performance for Highly Viscous Liquids](https://www.eppendorf.com/product-media/doc/en/340779/Liquid-Handling_Application-Note_376_ViscoTip_ViscoTip-Optimized-Performance-Highly-Viscous-Liquids.pdf): positive-displacement equipment study. Its viscosity limits and accuracy results are not RheoPipette operating limits.

The recording sequence is specific to RheoPipette; the references describe liquid handling.

**Previous:** [Portable parts to 3D print](Portable-parts-to-3D-print).

**Next:** [Firmware](Firmware).
