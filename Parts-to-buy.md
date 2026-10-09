# Parts to buy

License: CC BY-SA 4.0 — see [`LICENSE`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/LICENSE).

The one parts list, including parts to buy and parts to 3D print, is
[`BuildYourOwn/hardware/README.md`](https://github.com/The-Hybrid-Atelier/RheoBoard/blob/main/BuildYourOwn/hardware/README.md).

Tubing on that list is [Adafruit 4661](https://www.adafruit.com/product/4661): 1 m silicone, 3 mm ID, 5 mm OD, for air only. Fasteners are 4 mm zip ties. A count is not stated. Sample container: a GL45 lab reagent bottle is recommended. A beaker, cup, or any other fluid container is also fine. Between samples, clean the tube. TODO: how.

Portable power is a single-cell LiPo on the ESP32 Thing Plus JST connector. The vendored schematic says V_BATT, single cell, 4.2 V maximum. No battery part number is specified. TODO: the maintainer said 3–5 V; the datasheet maximum is 4.2 V. Confirm. Everyday wall power for the DIY build and the PCB is a 12 V plug. Pump and valve current does not go through the ESP32 5 V pin.
