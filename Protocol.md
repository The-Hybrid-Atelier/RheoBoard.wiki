Record pressure during a controlled aspiration and dispensing cycle with [RheoPipette](RheoPipette). Use the same pipetting method and operating conditions when comparing recordings.

The **plunger** is the pipette's mechanical push button. The **Qwiic button** is the separate electronic button used to stop recording.

The labeled device photo shows the actual RheoPipette. The plunger sequences use photographs of an **Eppendorf Research plus** from the manufacturer’s poster; they explain the two-stop action. RheoPipette uses a **Socorex** pipette, so follow its tactile stops rather than copying a photographed height.

## 1. Prepare the measurement

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/portable/protocol/rheopipette-controls.png" width="1000" alt="Actual RheoPipette with arrows identifying the top mechanical plunger, separate mounted Qwiic recording button, lower pressure sensor and tubing, and disposable tip">

| ESP32 Thing Plus — controller | Qwiic Button — stop recording | Qwiic MicroPressure — pressure sensor |
|---|---|---|
| <img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/esp32-thing-plus/esp32-thing-plus.jpg" width="230" alt="SparkFun ESP32 Thing Plus reference product photo, with metal ESP32 module and micro-USB connector"> | <img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/qwiic-button/qwiic-button.jpg" width="230" alt="SparkFun Qwiic Button reference product photo, showing its large central press button"> | <img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/qwiic-micropressure/qwiic-micropressure.jpg" width="230" alt="SparkFun Qwiic MicroPressure reference product photo, showing its metal pressure port"> |

*Component reference photos. Button appearance differs from the installed unit pictured above. The sensor's metal port is not a push button. Photo sources are listed in the [image catalog](https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/README.md).*

- Fit a clean, compatible tip securely. Check the adapter and sensor connections. Keep sample liquid out of the sensor connection.
- Select a volume within the pipette's operating range.
- Record the sample identity, temperature, volume setting, tip type, and pipetting method.
- Condition the tip consistently before recording. Pre-wetting depends on the liquid and method; three cycles are not a universal requirement. Eppendorf recommends at least five cycles for volatile liquids. Detergents may require compatible low-retention tips. See the [challenging-liquids poster](https://www.eppendorf.com/product-media/doc/en/336668/Liquid-Handling_Poster_Pipette_Multipette_Master-Your-Challenging-Liquids.pdf).
- Follow the laboratory's sample-handling and contamination-control procedures.

## 2. Choose the pipetting method

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/portable/protocol/plunger-photo-stops.png" width="1000" alt="Three actual Eppendorf plunger photographs aligned at the same body height: cap raised at rest, lowered to first stop, and lowered farther to second stop. Arrows point to the blue cap in each position.">

*Photographic excerpts from [Eppendorf’s challenging-liquids poster](https://www.eppendorf.com/product-media/doc/en/336668/Liquid-Handling_Poster_Pipette_Multipette_Master-Your-Challenging-Liquids.pdf), © 2017 Eppendorf. Frames reordered and labels/arrows added. Dotted guides are from the original figure; these are model-specific reference positions.*

**Find the stops before entering the sample.** Press gently: the first distinct increase in resistance marks the **first stop**, the end of the normal pipetting stroke. Pause there. Pressing farther through the extra stroke reaches the **second stop**. Release slowly and practice recognizing the two positions. Do not estimate “halfway down” or force the plunger.

The mechanism sets the stroke endpoint; your thumb controls how quickly you get there. A consistent endpoint alone does not make the pressure waveform repeatable.

| Method | Before aspiration | During dispensing | Remaining liquid |
|---|---|---|---|
| **Forward** — usual starting method for aqueous samples | Press to the first stop | Press to the first stop, then perform a second-stop blow-out | Blow-out expels residual liquid; complete removal is not guaranteed |
| **Reverse** — often useful for viscous or foaming samples | Press to the second stop | Press only to the first stop | Excess liquid intentionally remains in the tip |

Reverse pipetting draws in more than the selected volume. Ensure the tip has sufficient capacity and liquid cannot reach the adapter's sensor connection.

## 3. Start recording

**RheoData: start recording → confirm recording → hold still for the starting baseline.**

Keep the tip outside the liquid and the plunger at rest. Begin the manual cycle only after recording has started.

## 4. Run one cycle: choose forward or reverse

Follow **one** complete method below for each recording. The photos show the same tip positions in both methods; the starting stop and dispensing endpoint differ.

The action photographs are from the [University of York Chemistry Teaching Labs](https://chemtl.york.ac.uk/techniques/quantification/micropipettes/micropipetting-technique). They show a conventional pipette, not the RheoPipette assembly. They illustrate posture, immersion and wall contact; they do not establish plunger-stop position or delivered volume. Labels and arrows have been added.

Use the immersion depth specified for your pipette. The [Socorex Acura instructions, Fig. 4–5](https://www.socorex.com/images/Documents/LAB/Operating%20Instructions/Acura%20manual/Acura_manual_815_825_835_855_Operating_Instructions_EN_DE_FR.pdf) specify **2–3 mm**. The teaching photo is a placement example, not a depth scale.

### Forward pipetting

**First stop → release to rest → first stop → second-stop blow-out.**

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/portable/protocol/forward-action-photos.png" width="1000" alt="Forward method with actual reference photographs: upright aspiration, a close-up of the tip opening below the liquid surface, and dispensing with the tip against the vessel wall. Captions specify first stop before immersion, release to rest, then first followed by second for dispensing. Arrows identify the tip opening and wall contact.">

1. **Prepare outside the liquid.** Press to the **first stop** and hold.
2. **Aspirate.** Immerse the tip opening with the pipette upright, clear of the vessel bottom. Release slowly to rest with your thumb in contact; do not let the plunger snap up. Keep the opening submerged until uptake finishes, then withdraw vertically.
3. **Dispense.** Touch the tip to the receiving vessel’s inner wall. Press smoothly to the **first stop** and let liquid flow out. **Without releasing**, continue to the **second stop** for blow-out. Hold the plunger down while withdrawing, then release once the tip is clear.

[View the forward plunger-photo sequence](https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/portable/protocol/forward-photo-sequence.png).

### Reverse pipetting

**Second stop → release to rest → first stop only. Keep the excess in the tip.**

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/portable/protocol/reverse-action-photos.png" width="1000" alt="Reverse method using the same reference photos to show tip placement: upright aspiration, immersed tip opening, and dispensing against the receiving wall. Captions specify second stop before immersion, release to rest, then first stop only for dispensing with excess retained. The photos do not verify a reverse cycle or the plunger endpoint.">

1. **Prepare outside the liquid.** Press to the **second stop** and hold.
2. **Aspirate.** Immerse the tip opening with the pipette upright, clear of the vessel bottom. Release slowly to rest with your thumb in contact. Keep the opening submerged until uptake finishes, then withdraw vertically. More than the selected volume is drawn in.
3. **Dispense.** Touch the tip to the receiving vessel’s inner wall. Press smoothly to the **first stop only** and let liquid flow out. Hold there while withdrawing, then release once the tip is clear. **Do not blow the remaining excess into the receiving vessel.** Discard it after recording stops.

[View the reverse plunger-photo sequence](https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/portable/protocol/reverse-photo-sequence.png).

Avoid repeated pumping as a routine finishing action. It adds extra aspiration and dispensing events to the pressure trace.

## 5. Finish recording

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/portable/protocol/recording-button-photo.png" width="1000" alt="Close-up of the actual installed RheoPipette Qwiic board, with an arrow pointing to its large round silver-looking recording-stop button.">

*Press the Qwiic button, not the pipette plunger or the small buttons on the ESP32 Thing Plus.*

Hold the pipette still briefly after the final movement to capture the settling pressure. Press the RheoPipette's **Qwiic button** to stop recording. Confirm in RheoData that recording has stopped and the record is retained.

For reverse pipetting, discard the remaining excess into an appropriate waste vessel **after recording has stopped**.

## 6. Review and repeat

| Check the cycle | Match across repeats | Label the record |
|---|---|---|
| Bubbles, leaks, interrupted motion, unexpected retained liquid, extra strokes | Tip, volume, temperature, immersion depth, stroke timing and pauses | Forward or reverse; identify forward blow-out; flag irregular cycles |

Compare recordings made with the same method and conditions. Reaching the same stop with a different thumb speed can produce a different pressure trace.

This procedure records pressure; it does not by itself establish delivered-volume accuracy or viscosity. The modified RheoPipette assembly requires its own validation for those measurements.

## Technique references

- [Socorex Acura manual 815/825/835/855 operating instructions](https://www.socorex.com/images/Documents/LAB/Operating%20Instructions/Acura%20manual/Acura_manual_815_825_835_855_Operating_Instructions_EN_DE_FR.pdf): forward and reverse pipetting sequences and plunger stops.
- [Thermo Fisher Finnpipette F1 instructions](https://documents.thermofisher.com/TFS-Assets/LCD/manuals/F1%20IFU%201508980-08.pdf): controlled plunger movement, tip conditioning, and pipetting technique.
- [Eppendorf: Master Your Challenging Liquids](https://www.eppendorf.com/product-media/doc/en/336668/Liquid-Handling_Poster_Pipette_Multipette_Master-Your-Challenging-Liquids.pdf): liquid-specific technique and tip selection.
- [Eppendorf Application Note 376: ViscoTip — Optimized Performance for Highly Viscous Liquids](https://www.eppendorf.com/product-media/doc/en/340779/Liquid-Handling_Application-Note_376_ViscoTip_ViscoTip-Optimized-Performance-Highly-Viscous-Liquids.pdf): positive-displacement equipment study. Its viscosity limits and accuracy results are not RheoPipette operating limits.

The recording sequence is specific to RheoPipette; the references describe liquid handling.

For further photographic technique examples, see [Addgene’s pipetting protocol](https://www.addgene.org/protocols/pipetting/) and the [University of York’s micropipetting guide](https://chemtl.york.ac.uk/techniques/quantification/micropipettes/micropipetting-technique). This recording protocol uses a single controlled cycle; extra rinsing or pumping is a separate action.

Photo sources and adaptations are documented in the [image catalog](https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/README.md). University of York, Eppendorf and SparkFun photographs remain under their respective owners’ terms.

**Previous:** [Portable parts to 3D print](Portable-parts-to-3D-print).

**Next:** [Firmware](Firmware).
