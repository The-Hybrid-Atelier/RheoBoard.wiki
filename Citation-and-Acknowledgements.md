Hoang Vuong and Cesar Torres describe this routine in [RheoMap: Mapping Inks, Gels, Pastes, and Slurries within a Rheological Embedding Space using Retraction-Extrusion Pressure Sensor Vectors](https://doi.org/10.1145/3706598.3713835) (CHI 2025, Yokohama). In that work, each pulse is kept as a sensor vector so materials can be compared, watched as they change, and told apart by concentration. RheoBoard is open hardware for running the pulse and streaming the pressure trace.

## RheoPipette protocol references

- [SparkFun 1500 mAh battery (PRT-26059)](https://www.sparkfun.com/lithium-ion-battery-1500mah-iec62133-certified.html): portable power for the ESP32 Thing Plus.
- [SparkFun Qwiic Button](https://www.sparkfun.com/sparkfun-qwiic-button-red-led.html): product photograph.
- [University of York, Micropipetting Technique](https://chemtl.york.ac.uk/techniques/quantification/micropipettes/micropipetting-technique): source of the tip-placement photographs.
- [American Laboratory, protein-sample study and Figure 1](https://www.americanlaboratory.com/914-Application-Notes/1133-Increasing-Precision-When-Pipetting-Protein-Samples-Assessing-Reliability-of-the-Reverse-Pipetting-Technique/): forward dispensing followed by blow-out, retained excess in reverse pipetting, reduced foaming in protein samples, and source for the adapted plunger-sequence diagrams.
- [RheoPipette inline-adapter instructions](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/RheoPipette/RheoPipette_CAD/inline_pipette_sensor_prototype.scad): assembly checks, dry sensor branch, manual tip removal, and complete-assembly volume-calibration notes.
- [Socorex Acura instructions, Forward / Fig. 4 and Reverse / Fig. 5](https://www.socorex.com/images/Documents/LAB/Operating%20Instructions/Acura%20manual/Acura_manual_815_825_835_855_Operating_Instructions_EN_DE_FR.pdf): stops, immersion depth, aspiration pause, wall withdrawal, excess disposal, and manufacturer calibration instructions.
- [Finnpipette F1 instructions, Pipetting techniques, p. 7](https://documents.thermofisher.com/TFS-Assets/LCD/manuals/F1%20IFU%201508980-08.pdf): conditioning, controlled plunger movement and retaining excess during reverse pipetting. Socorex instructions determine the immersion depth in these protocols.
- [IKA technique guide and sample-selection table](https://www.ika.com/en/Knowledge-Center/Knowledge-Base-ckb/Correct-Pipetting-Techniques-for-Different-Sample-Types-ckbb-161.html): water-like solutions, filtered tips for nucleotide samples, wide-bore tips and slow handling for viscous samples, and illustration references.
- [Implen, Forward vs Reverse Pipetting](https://implen.com/implen-academy/forward-vs-reverse-pipetting/): water-like samples, low-surface-tension and volatile liquids, retained excess, and liquid-specific method selection.
- [Sartorius, Reverse Pipetting](https://www.sartorius.com/en/products/pipetting/reverse-pipetting): viscous, oily, foaming and volatile liquids; excess disposal and avoiding blow-out into the sample.
- [Microlit, Reverse pipetting technique](https://www.microlit.us/faqs/what-is-reverse-pipetting-technique/): vertical aspiration, slow plunger release, angled dispensing against the receiving wall, and wall withdrawal.
- [Eppendorf challenging-liquids poster](https://www.eppendorf.com/product-media/doc/en/336668/Liquid-Handling_Poster_Pipette_Multipette_Master-Your-Challenging-Liquids.pdf): reverse pipetting for viscous liquids, aerosol protection and liquid-specific preparation.
- [Image sources and adaptations](https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/README.md).

- [Forward plunger-stop overview](https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/portable/protocol/ika-forward-plunger-stops.webp) and [reverse plunger-stop overview](https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/portable/protocol/ika-reverse-plunger-stops.webp).
- [Izon, Pipetting Techniques](https://support.izon.com/pipetting-techniques): original illustrations, suitable pipette range, calibration, angled delivery, and avoiding bubbles in sensitive fluid systems.
- [RheoPipette controls](https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/portable/protocol/rheopipette-controls.png).

**Protocols:** [Forward pipetting](Protocol-Forward-Pipette) · [Reverse pipetting](Protocol-Reverse-Pipette)

## Support page references

Sources for [Safety](Safety), [Calibration and measurement](Calibration-and-measurement), [Assembly tools](Assembly-tools), [Specifications](Specifications), and [FAQ](FAQ).

- [Adafruit ZR370-02PM pump guidance](https://www.adafruit.com/product/4699): voltage, air-only use, and intermittent operation.
- [SparkFun Qwiic MicroPressure](https://www.sparkfun.com/sparkfun-qwiic-micropressure-sensor.html): absolute-pressure sensing and sensor datasheet.
- Original-v1 RheoBoardPCB firmware: [host-power connections](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/code/RheoBoardPCB#pcb-connections-and-configuration) and [controls](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/code/RheoBoardPCB#controls), including the `PRESSURE` command.
- [RheoPipette sources above](#rheopipette-protocol-references): inline-adapter fit and calibration notes, Socorex instructions, and pipetting-method references.
