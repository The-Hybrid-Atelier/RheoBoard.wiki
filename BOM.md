This BOM covers the **RheoBoard v2 Altium PCB**. For the DIY panel, see [Parts to buy](Parts-to-buy). For RheoPipette, see [Portable parts to buy](Portable-parts-to-buy).

<a id="v105-assembly-package"></a>
Building v1.05? Use the [v1.05 KiCad BOM and assembly package](RheoBoard_v1.05-BOM#v105-assembly-package).

## v2 components

| Item | File | Use |
|---|---|---|
| Purchasing BOM | [BOM_RheoBoard_v2.xlsx](https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/main/RheoBoard_PCB/RheoBoard_v2/BOM/BOM_RheoBoard_v2.xlsx) | Reviewed purchasing part numbers, order quantities and USD unit prices for five boards. |
| Design BOM | [RheoBoard_v2-design-BOM.csv](https://raw.githubusercontent.com/wiki/The-Hybrid-Atelier/RheoBoard/files/RheoBoard_v2-design-BOM.csv) | Look up schematic part numbers, reference designators and quantities for one board. |
| Bare-board artwork | [Gerber layers](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/RheoBoard_PCB/RheoBoard_v2/Manufacturing/Gerber) · [NC drill files](https://github.com/The-Hybrid-Atelier/RheoBoard/tree/main/RheoBoard_PCB/RheoBoard_v2/Manufacturing/NC-Drill) | View the copper, solder mask, silkscreen and drill patterns. |

**Parts for five boards cost an estimated US$334.16**, or **US$66.83 per board**, at November 24, 2026 catalog prices. This covers the electronics ($235.96), 10 ZR370-02PM pumps ($71.60) and 10 external FA0520E valves ($26.60). PCB fabrication, assembly, shipping and tax are additional.

Each board uses 120 electronic components, two pumps and two valves. The estimate includes 20 valve headers for J8 and J9 to meet the supplier minimum. Five boards use 10 of them. The 11 bare test pads per board are etched into the copper.

## Full component reference

The [purchasing workbook](https://raw.githubusercontent.com/The-Hybrid-Atelier/RheoBoard/main/RheoBoard_PCB/RheoBoard_v2/BOM/BOM_RheoBoard_v2.xlsx) prices all 43 parts groups. Its **Part review** tab documents six reviewed groups, including five that still need a fit or electrical check. The component list below gives the original Altium part numbers.

<details>
<summary>View the component list by reference designator</summary>

### Control, sensing and power

| References | Qty | Component | Manufacturer and schematic part number |
|---|---:|---|---|
| `U1` | 1 | 16-channel PWM controller · TSSOP-28 | NXP Semiconductors `PCA9685PW,118` |
| `S1` | 1 | 25 psi absolute pressure sensor · MPRLS, I²C | Honeywell `MPRLS0025PA00001A` |
| `U2`, `U3` | 2 | 3 A step-down regulator · SOT-563 · U2 supplies 4.5 V and U3 supplies 6 V | Texas Instruments `TPS563203DRLR` |
| `U4` | 1 | 3 A step-down regulator · SOT-23-6 · 3.3 V output | Texas Instruments `TPS56339DDCT` |
| `L1`, `L2` | 2 | 2.2 µH inductor · 12.5 × 12.5 mm footprint. The listed part cannot span the 7 mm pad gap. | Vishay `IFSC1515AHER2R2M01` |
| `L3` | 1 | 4.7 µH inductor · 6.8 × 6.5 mm footprint | Sumida `0630CDMCCDS-4R7MC` |
| `D8` | 1 | P-channel MOSFET · SOT-23 | Diodes Inc. `DMG3415U-7` |
| `D9` | 1 | 5.1 V Zener · SOD-123 | Diodes Inc. `BZT52C5V1-7-F` |

### Drivers and indicators

| References | Qty | Component | Manufacturer and schematic part number |
|---|---:|---|---|
| `D1`, `D3`, `D5`, `D7`, `D14`, `D15`, `D20`, `D21` | 8 | N-channel MOSFET · SOT-23 | Alpha & Omega `AO3400A` |
| `D12`, `D13`, `D18`, `D19` | 4 | 3 A, 40 V flyback diode · SMB footprint, SMC listed part | onsemi `SS34` |
| `LED1`, `LED2`, `LED3`, `lLED1`, `lLED2`, `lLED3` | 6 | Red indicator · 0805 | ams OSRAM `LS R976-NR-1-0-20-R18` |
| `D10`, `D11`, `D16`, `D17`, `LED4`, `LED5`, `LED6` | 7 | Green LED · 0805 footprint, 0603 listed part | Lite-On `LTST-C190GKT` |

### Connectors, switches and test points

| References | Qty | Component | Manufacturer and schematic part number |
|---|---:|---|---|
| `J1`, `J3`, `J4`, `J5` | 4 | 4-pin Qwiic connector · SMD | SparkFun `14417` |
| `J2`, `J7` | 2 | 4-pin header · 2.54 mm, through-hole | Samtec `TS-104-T-A` |
| `J6` | 1 | DC barrel jack · 2.1 × 5.5 mm | Würth Elektronik `694106301002` |
| `J8`, `J9` | 2 | 2-pin XH valve header · 2.50 mm, through-hole | JST `B2B-XH-A` |
| `SW1`, `SW2`, `SW3`, `SW4` | 4 | Momentary tactile switch · through-hole | Omron `B3F-1020` |
| `TP1`, `TP2` | 2 | White miniature test point · through-hole | Keystone `5002` |

### Capacitors

| References | Qty | Component | Manufacturer and schematic part number |
|---|---:|---|---|
| `C1`, `C2`, `C3`, `C5`, `C6`, `C9`, `C12`, `C19`, `C20`, `C21`, `C22` | 11 | 100 nF, 50 V · 0805 | Nextgen `0805B104K500BD` |
| `C4` | 1 | 1 nF, 50 V · 0805 | Yageo Group `C0805C102K5HACAUTO` |
| `C7`, `C8`, `C10`, `C11` | 4 | 10 µF, 50 V · 0805 | Nextgen `0805W106K500CC` |
| `C13`, `C14` | 2 | 18 pF, 50 V · 0805 | Yageo Group `C0805C180J5HACTU` |
| `C15`, `C16`, `C25`, `C26` | 4 | 22 µF, 6.3 V · 0603 | Murata `GRM188C80J226ME15D` |
| `C17`, `C18` | 2 | 22 µF, 6.3 V · 0603, on the 6 V valve rail | Murata `GRM188C80J226ME15D` |
| `C23`, `C24` | 2 | 10 µF, 25 V · 0805 | Nextgen `0805W106K250CC` |
| `C28`, `C29`, `C30`, `C31` | 4 | 100 µF, 25 V polymer · 10 × 12.4 mm, matching the PCB lands | Würth Elektronik `875075561005` |

### Resistors (0805)

| References | Qty | Component | Manufacturer and schematic part number |
|---|---:|---|---|
| `R21` | 1 | 30 Ω, 1% | Yageo Group `RC0805FR-0730RL` |
| `R31`, `R32`, `R37`, `R38` | 4 | 100 Ω, 1% | Panasonic `ERJ6ENF1000V` |
| `R9`, `R10`, `R11`, `R13`, `R14`, `R15`, `R29`, `R30`, `R35`, `R36` | 10 | 220 Ω, 1% | TE Connectivity `CRGCQ0805F220R` |
| `R25` | 1 | 470 Ω, 5% | TE Connectivity `CRGCQ0805J470R` |
| `R12`, `R17` | 2 | 1 kΩ, 1% | Yageo Group `RC0805FR-071KL` |
| `R1`, `R2`, `R3`, `R4`, `R6`, `R7`, `R8`, `R33`, `R34`, `R39`, `R40` | 11 | 10 kΩ, 1% | Vishay `CRCW080510K0FKEA` |
| `R19` | 1 | 20 kΩ, 1% | Panasonic `ERJ6ENF2002V` |
| `R27` | 1 | 24 kΩ, 1% | Yageo Group `RC0805FR-0724KL` |
| `R20` | 1 | 30 kΩ, 1% | Stackpole Electronics `RMCF0805FT30K0` |
| `R41` | 1 | 36.5 kΩ, 1% | Stackpole Electronics `RMCF0805FT36K5` |
| `R26` | 1 | 75 kΩ, 1% | Bourns `CR0805-FX-7502ELF` |
| `R22`, `R23`, `R28` | 3 | 100 kΩ, 1% | Yageo Group `RC0805FR-07100KL` |
| `R16` | 1 | 130 kΩ, 1% | Yageo Group `RC0805FR-07130KL` |
| `R24` | 1 | 174 kΩ, 1% | Vishay `CRCW0805174KFKEA` |
| `R18` | 1 | 270 kΩ, 5% | Yageo Group `RC0805JR-07270KL` |

### Pumps, external valves and bare pads

| References | Qty | Component | Connection |
|---|---:|---|---|
| `PUMP_1`, `PUMP_2` | 2 | ZR370-02PM, 4.5 V air pump | Board-mounted pump terminals |
| `VALE_1`, `VALE_2` | 2 | FA0520E, 6 V valve | External, one each at J8 and J9 |
| `PUMP1`, `PUMP2`, `VALE1`, `VALE2`, `12V`, `6V`, `4V5`, `3V3`, `GND` (×3) | 11 | 1 mm copper probe pad | Etched into the PCB |

</details>

[Earlier revisions](Versions)

**Next** · [PCB Design](PCB-Design)
