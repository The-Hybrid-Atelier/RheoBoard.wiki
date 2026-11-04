Hoang Vuong and Cesar Torres describe this routine in [RheoMap: Mapping Inks, Gels, Pastes, and Slurries within a Rheological Embedding Space using Retraction-Extrusion Pressure Sensor Vectors](https://doi.org/10.1145/3706598.3713835) (CHI 2025, Yokohama). In that work, each pulse is kept as a sensor vector so materials can be compared, watched as they change, and told apart by concentration. RheoBoard is open hardware for running the pulse and streaming the pressure trace.

## RheoPipette protocol references

Socorex instructions guide model-specific handling. Recording controls and timing follow the RheoPipette workflow. Optional waste-clearing repeats are project-specific cleanup, not a procedure prescribed by the manufacturers below.

- [Socorex Acura instructions, Forward / Fig. 4 and Reverse / Fig. 5](https://www.socorex.com/images/Documents/LAB/Operating%20Instructions/Acura%20manual/Acura_manual_815_825_835_855_Operating_Instructions_EN_DE_FR.pdf): stop positions, immersion depth, wall withdrawal and excess disposal; also manufacturer calibration guidance.
- [Finnpipette F1 instructions, Pipetting techniques, p. 7](https://documents.thermofisher.com/TFS-Assets/LCD/manuals/F1%20IFU%201508980-08.pdf): tip conditioning, controlled plunger movement and reverse-pipetting excess.
- [American Laboratory, protein-sample study and Figure 1](https://www.americanlaboratory.com/914-Application-Notes/1133-Increasing-Precision-When-Pipetting-Protein-Samples-Assessing-Reliability-of-the-Reverse-Pipetting-Technique/): forward/reverse stop sequences, foaming protein samples and the basis for the adapted sequence diagrams.
- [IKA technique guide and sample-selection table](https://www.ika.com/en/Knowledge-Center/Knowledge-Base-ckb/Correct-Pipetting-Techniques-for-Different-Sample-Types-ckbb-161.html): water-like and viscous sample selection, filtered and wide-bore tips, and source artwork for the adapted action illustrations and plunger close-ups.
- [Implen, Forward vs Reverse Pipetting](https://implen.com/implen-academy/forward-vs-reverse-pipetting/): method selection for water-like, volatile and low-surface-tension liquids.
- [Sartorius, Reverse Pipetting](https://www.sartorius.com/en/products/pipetting/reverse-pipetting): viscous and foaming liquids; retained excess and waste disposal.
- [Microlit, Reverse pipetting technique](https://www.microlit.us/faqs/what-is-reverse-pipetting-technique/): upright aspiration, controlled release and angled wall dispensing.
- [Izon, Pipetting Techniques](https://support.izon.com/pipetting-techniques): pipette-range selection, angled delivery and bubble avoidance.
- [Eppendorf challenging-liquids poster](https://www.eppendorf.com/product-media/doc/en/336668/Liquid-Handling_Poster_Pipette_Multipette_Master-Your-Challenging-Liquids.pdf): viscous-liquid handling, retained films, aerosol protection and liquid-specific preparation.
- [RheoPipette inline-adapter instructions](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/RheoPipette/RheoPipette_CAD/inline_pipette_sensor_prototype.scad): assembly checks, dry sensor branch, manual tip removal and assembly calibration.
- [SparkFun 1500 mAh battery (PRT-26059)](https://www.sparkfun.com/lithium-ion-battery-1500mah-iec62133-certified.html): portable power for the ESP32 Thing Plus.
- [SparkFun Qwiic Button](https://www.sparkfun.com/sparkfun-qwiic-button-red-led.html): source photograph for the annotated stop-recording image in both protocols.
- [University of York, Micropipetting Technique](https://chemtl.york.ac.uk/techniques/quantification/micropipettes/micropipetting-technique): tip-placement photographs, forward blowout and checking for liquid left in the tip.
- [Image sources and adaptations](https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/img/README.md).

**Protocols:** [Forward pipetting](Protocol-Forward-Pipette) · [Reverse pipetting](Protocol-Reverse-Pipette)

## Support page references

Sources for [Safety](Safety), [Calibration and measurement](Calibration-and-measurement), [Assembly tools](Assembly-tools), [Specifications](Specifications), and [FAQ](FAQ).

- [Adafruit ZR370-02PM pump guidance](https://www.adafruit.com/product/4699): voltage, air-only use, and intermittent operation.
- [SparkFun Qwiic MicroPressure](https://www.sparkfun.com/sparkfun-qwiic-micropressure-sensor.html): absolute-pressure sensing and sensor datasheet.
- Original-v1 RheoBoardPCB firmware: [host-power connections](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/code/RheoBoardPCB#pcb-connections-and-configuration) and [controls](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/code/RheoBoardPCB#controls), including the `PRESSURE` command.
- [RheoPipette sources above](#rheopipette-protocol-references): inline-adapter fit and calibration notes, Socorex instructions, and pipetting-method references.
