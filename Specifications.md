The current custom PCB is **v2**. The repository release is **version 1**. [Version history](Versions)

## RheoBoardOTS - DIY

- Two air pumps, one valve, and two L298N drivers.
- ESP32 Thing Plus, PCA9685, Qwiic MicroPressure, and Qwiic Button.
- Panel: **218 × 208 × 3 mm**; zip-tie mounting.
- Power: USB to ESP32; separate **12 V** adapter to drivers.
- Default REP: **1200 ms** window; 250 ms baseline, 250 ms retract, 250 ms extrude, then relaxation.
- Pressure trace: **66 slots at 18 ms spacing**, in pascals over BLE. Delayed conversions can repeat a reading; USB reports phases and sample count.

[Parts and ratings](Parts-to-buy) · [Print dimensions](Parts-to-3D-print) · [Wiring](Assembly-instructions) · [Firmware mapping and defaults](Firmware#i2c-addresses)

## PCB v2

- **136.04 × 88.34 mm** board outline with two copper layers.
- **12 V** input at J6. The pump rail is **4.5 V** and the valve rail is **6 V** nominal.
- Two ZR370 pumps and two FA0520E valves. The external valves connect at **J8** and **J9**.

[Altium project and board layout](RheoBoard_v2-PCB-Design) · [Firmware compatibility](Firmware#firmware-compatibility)

## RheoPipette - Portable

- Manual Socorex pipette, inline adapter, and disposable tip.
- ESP32 Thing Plus, Qwiic MicroPressure, and Qwiic Button.
- Adapter mesh: approximately **19.4 × 11 × 30 mm**; one ESP32 tray and two sensor/button trays.
- Power: USB or protected **3.7 V, 1500 mAh** battery; **4.2 V maximum**. No pump supply.

[Portable parts](Portable-parts-to-buy) · [Print files](Portable-parts-to-3D-print) · [Protocols](Protocol)

Check [firmware compatibility](Firmware#firmware-compatibility) for the exact build; DIY controls and timing do not apply to every version.

## Earlier revisions

### PCB v1.05

- **109 × 126.4 mm**, two copper layers, **1.6 mm** thick.
- Regulated **12 V** input; nominal **4.5 V pump, 5.4 V valve, 3.3 V logic** rails.
- Two pump channels, two external-valve channels, onboard MPRLS.
- External ESP32 host at **J9**; PCA9685 drives pumps and valves.
- Assembly package: **142 positions**, including five through-hole connectors; pumps excluded.

[v1.05 board overview](RheoBoard_v1.05) · [v1.05 BOM and order files](RheoBoard_v1.05-BOM#v105-assembly-package)

[References](Citation-and-Acknowledgements#support-page-references)
