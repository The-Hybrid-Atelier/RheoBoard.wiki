Disconnect USB, battery, and 12 V before wiring, soldering, or changing tubing.

## Power and stopping

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/safety/shock.png" width="72" alt="Disconnect power before wiring">

- **Stop pumps and valves by removing 12 V.** Buttons, app closure, and Bluetooth disconnection do not physically cut power.
- Use regulated, center-positive **12 V, 2 A** power. Keep 12 V and actuator current off the ESP32 power pins.
- Never connect the roughly **4.5 V pumps or 6 V valve directly to 12 V**.
- Stop for unexpected movement, excess current, or heat.

### DIY panel

- Confirm the listed **5.5 × 2.5 mm plug / 5.5 × 2.1 mm jack** fit before power-on.
- Keep `5V-EN` fitted on both L298N modules. Keep their +5 V outputs separate from each other, the ESP32, and other supplies.
- PWM control requires a shared signal-ground reference between PCA9685 and L298N.
- Upload and check startup with **USB only**; startup briefly pulses outputs. Follow [wiring and power checks](Assembly-instructions#connect-drivers-and-power) and [first power-on](Assembly-instructions#first-power-on).

### PCB

- First check unloaded rails with the controller and loads disconnected, using a current-limited supply.
- **v2** uses J8 and J9 for the two 6 V valves. Check the PCB revision before connecting a host cable. [PCB Design](PCB-Design#connectors)
- **v1.05** uses J9 for the ESP32 host. Its local powered sensor ports have a different connection. [v1.05 connectors](RheoBoard_v1.05-PCB-Design#connectors)
- **Original v1:** follow its host-power instructions listed in References to avoid tying regulator outputs together. Do not hot-plug.

## Battery

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/safety/battery.png" width="72" alt="Protected single-cell battery">

- Use the [specified protected pack](Portable-parts-to-buy): **3.7 V nominal, 4.2 V maximum**, for the ESP32 controller.
- Before substituting, check chemistry, protection, voltage, connector polarity, and charger compatibility.
- Do not short the plug. Stop using a hot, swollen, or damaged pack.

## Soldering

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/safety/burn.png" width="72" alt="Hot soldering iron">

- Disconnect all power; avoid touching the hot iron.
- See [Assembly tools](Assembly-tools) and the [v1.05 assembly scope](RheoBoard_v1.05-BOM#v105-assembly-package) for parts requiring soldering.

## Air and pumps

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/safety/eye.png" width="72" alt="Keep ports away from eyes">

- Keep tubing, nozzles, and open ports away from your eyes.
- Keep liquid out of air pumps and the sensor branch.
- Printed caps, tubes, and adapters are **not pressure-rated**; sensor ratings do not rate the assembly.
- Give pumps at least as much **rest time as run time**. This is intermittent use, not a PWM limit.

## RheoPipette

- Keep liquid in the tip and the sensor connection dry; allow room for reverse-pipetting excess.
- Support the adapter and remove tips manually. **Do not use the tip ejector.**
- Follow the [forward](Protocol-Forward-Pipette) or [reverse](Protocol-Reverse-Pipette) protocol for recording and disposal.

[References](Citation-and-Acknowledgements#support-page-references)
