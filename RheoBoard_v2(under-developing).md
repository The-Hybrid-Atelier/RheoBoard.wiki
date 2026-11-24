**RheoBoard v2** is the current custom PCB. This assembled and tested revision drives two ZR370 pumps and two external FA0520E valves and reads an onboard MicroPressure sensor. The two-layer board measures 136.04 × 88.34 mm and is marked `RheoBoard_V2`.

## v2 board overview

<a href="https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/main/RheoBoard_PCB/RheoBoard_v2/Previews/v2-board-perspective.png"><img src="https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/main/RheoBoard_PCB/RheoBoard_v2/Previews/v2-board-perspective.png" width="1000" alt="Angled view of RheoBoard v2 showing the two pumps and external valve connectors J8 and J9"></a>

Connect regulated 12 V at J6. Valve 1 plugs into J8 and valve 2 into J9. The external controller shares the sensor’s 3.3 V I²C bus through the Qwiic ports. [Board top view](PCB-Design#board-top-view) · [Connector pinouts](PCB-Design#connectors)

## Schematic and board layout

<img src="https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/images/pcb-v2-circuit-overview.png" width="920" alt="Block diagram showing how the 12 V input supplies three regulated rails and how the I²C controller drives the pumps and valves">

[Altium project download](PCB-Design#v2-files-and-libraries) · [Circuit diagrams](PCB-Design#schematic) · [Top and bottom copper](PCB-Design#pcb-layout)

[Bill of materials](BOM#v2-components) · [Earlier PCB revisions, including v1.05](Versions#earlier-revisions)

## Order bare boards from JLCPCB

1. Download the [v2 fabrication ZIP](https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/ce636eaafe96af56974af7069b2884368c2c0b33/RheoBoard_PCB/RheoBoard_v2/Manufacturing/JLCPCB/RheoBoard_v2-original-Altium-for-review.zip). Upload the ZIP as-is using **Add Gerber file** on the [JLCPCB quote page](https://cart.jlcpcb.com/quote). It contains the original Altium Gerber and drill files.
2. Check that the preview shows **2 layers** and a **136.04 × 88.34 mm** board. Use these settings for five bare boards.

   | Setting | Select |
   | --- | --- |
   | Board and quantity | FR-4, single PCB, 1 design, 5 boards |
   | Finished thickness and copper | **0.4 mm**, 1 oz on both sides |
   | Finish and colors | ENIG, green solder mask, white silkscreen |
   | Vias and electrical test | Tented vias, flying-probe test |
   | PCB assembly and stencil | Both off |

3. Set **Confirm production file** to **Yes** and select **Do not confirm automatically**. Paste this into the order remarks, then choose **Review Before Payment** at checkout.

   > Please confirm the two 9 mm pump holes are unplated and all seven slots are plated (four pump slots and three J6 power-jack slots). Check that the four pump slots have enough bottom copper for plating. Please also check the copper at the board edge and the eight 3.2 mm routed openings. Contact me for approval before changing the artwork.

4. When JLCPCB sends the production files, compare them with the [original top and bottom copper preview](https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/ce636eaafe96af56974af7069b2884368c2c0b33/RheoBoard_PCB/RheoBoard_v2/Previews/RheoBoard_v2-Gerber.png). Approve fabrication once JLCPCB confirms the hole plating, slot copper and edge clearances. [JLCPCB production-file confirmation guide](https://jlcpcb.com/help/article/how-to-confirm-the-production-file)
