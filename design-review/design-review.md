# Design review: IoT_Node

2026-12-23 · PowerLab KiCad Assistant · 4 review rounds

## Summary
- **Board:** 80 × 50 mm, 4 layers (L1 signals and power, L2 GND, L3 3.3 V, L4 signals), 70 parts, 4 mounting holes, 3 fiducials
- **DRC** (kicad-cli, zones refilled, all track errors, schematic parity): 0 errors, 1 warning, 0 unconnected, 0 parity differences
- **Routing:** 28 connections by the PowerLab router. Power, ground, crystals, the regulator, the Ethernet pairs, the IMU bus and one jack LED line by hand.
- **Result:** 7 findings fixed in 4 rounds. None need you. 2 accepted by the user. Still open: 4 Medium, 2 Low, 1 Cosmetic.
- **Verdict:** Ready to order, with the PCBWay stackup given under "Checked and fine".

## Open findings
### Medium
| # | Rule | Where | Finding | Confidence | Fix |
|---|---|---|---|---|---|
| F1 | TST-001 | Whole board | There are no test points on 5 V, 3.3 V or GND (High in the handbook, lowered here because capacitor pads can be probed on a prototype). | Certain | Add test points in the schematic if you want them. |
| F2 | GND-009 | [Between U2 and U4](kicad:refs=U2,U4) | Five Ethernet control and clock vias have their nearest GND via 2.1 to 3.6 mm away. The limit is about 5 mm; closer is better. | Certain | Add GND vias there if the board is redrawn. |
| F3 | STK-005 | [Bottom Ethernet signals](kicad:net=RMII_REF_CLK) | Signals on L4 run over the 3.3 V plane, not GND. They no longer cross a gap in it. | Certain | Normal for this layer order. Accept. |
| F4 | §3.5 | [J1, second 5 V pin](kicad:refs=J1) | The lower USB-C 5 V pin joins the other through one via at each end. | Certain | Accept: the upper pin connects directly on the top layer. |

### Low
| # | Rule | Where | Finding | Confidence | Fix |
|---|---|---|---|---|---|
| F5 | §3.4 | [IMU chip select](kicad:net=IMU_SPI_NSS) | 16.6 mm of track for 10.3 mm of distance. It goes round the sensor so that nothing runs under it. | Certain | Keep. |
| F6 | XTL-003 | [Under Y1](kicad:refs=Y1&net=%2FProject%20Architecture%2FMCU%2FNRST) | The reset line passes under Y1 on the bottom layer, with the GND plane between them. | Certain | Keep: it is a slow line behind a plane. |

### Cosmetic
| # | Rule | Where | Finding | Confidence | Fix |
|---|---|---|---|---|---|
| F7 | SLK | Whole board | 17 small parts have no printed label for lack of space, and the lab's credit text is not printed. | Certain | Use the placement drawing for assembly. |

## Accepted by the user
| Date | Where | Finding | Decision |
|---|---|---|---|
| 2026-12-23 | [D1 and U1](kicad:refs=D1,U1) | D1 limits a full surge to 9.2 V (SMF series datasheet, Rev 2.2, p 2), but U1's input is rated for 6 V at most (TLV62569 datasheet, SLVSDG1C, p 3). A strong surge on the USB 5 V line could damage U1. | Accepted for the prototype. Use a good USB supply. Choose a regulator with a higher input rating before any later version. |
| 2026-12-23 | [Ethernet pairs, U4 to J3](kicad:refs=U4,J3) | The two lines of each pair differ in length: RX by 7.0 mm, TX by 3.7 mm (HS-005, guideline 1.27 mm). The cause is the jack's pin order. | Accepted for the prototype, at 10/100 Mbit/s: about 0.05 ns against an 8 ns bit. |

## Fixed during the review
| Round | Rule | Where | Change |
|---|---|---|---|
| 1 | DFA-007 | Board corners | Added three fiducials for assembly machines. |
| 1 | §3.5 | Whole board | Added 147 GND stitching vias, about 5 mm apart. |
| 1 | §3.4 | [Reset line](kicad:net=%2FProject%20Architecture%2FMCU%2FNRST) | Cut a 90° corner to 45°. |
| 1 | DFM-001 | FID1 | Moved a GND via that was 0.40 mm from the fiducial (0.60 mm needed). |
| 2 | STK-005 | [RMII_TXD0 and RMII_TXD1](kicad:net=RMII_TXD1) | Moved the edge of the Ethernet 3.3 V area to x = 150.85 mm. Both lines crossed the gap before. |
| 3 | THM-004 | [Under U4](kicad:refs=U4) | The 9 heat vias now join the GND planes solidly instead of through thin spokes. |
| 4 | HS-002 | [Ethernet pairs](kicad:refs=U4,J3) | Recalculated with PCBWay's published stackup: the old 0.24 mm lines with a 0.2 mm gap give 89 ohm. Now 0.20 mm with a 0.24 mm gap, which gives 99 ohm (target 100). The routes did not move. |

## Placement changes during routing
| Part | Change | Why |
|---|---|---|
| [C6](kicad:refs=C6) | turned 180° | its 3.3 V pad now faces its MCU pin |
| [C7](kicad:refs=C7) | turned 180° | its 3.3 V pad now faces its MCU pin |
| [C26](kicad:refs=C26) | moved 0.35 mm right | made room for the PHY's LED line |

## Checked and fine
- L2 is one continuous GND plane (STK-002, GND-001).
- Each MCU, IMU and PHY supply capacitor of 100 nF at a pin is 1.1 to 2.8 mm from it (PWR-006).
- The regulator's input capacitor is 2.1 mm from its input pin, on the same side (SMPS-001, SMPS-002).
- No vias in SMD pads other than the PHY's heat vias, and no foreign tracks under L1 or the IMU (VIA-001, §3.4).
- The Ethernet pairs have no vias and stay on L1 over GND (HS-003, HS-004).
- Each USB-C CC pin has its own resistor (HS-010).
- Parts are at least 0.5 mm apart (`check_part_spacing` clean).
- The one DRC warning is U4: its heat vias differ from the library on purpose. Updating U4 from the library would undo this.

- Footprints match the datasheet drawings, including pin order (DFA-001):

| Part | Footprint against datasheet | Source |
|---|---|---|
| J1 USB4125-GF-A | pads, slots and pin order identical; front face flush with the board edge | GCT drawing A6, p 1 |
| J3 HR911105A | all 16 holes within 0.02 mm; pin order and LED polarity right; front face flush with the board edge | HanRun Rev A/2, p 1 and 3 (LCSC copy) |
| L1 NRS4018T2R2MDGJ | identical to the recommended pads | Taiyo Yuden 2021 catalogue, p 52 (LCSC copy) |
| F1 ASMD1206-100-16V | standard 1206 pads fit the 3.0 to 3.6 mm body; the datasheet pages read give no pad drawing | JDT Fuse, p 6 (LCSC copy) |
| D1 SMF5.0A | pads cover the leads; cathode on +5V; the datasheet's package page gives no pad drawing | R+O Rev 2.2, p 2 (LCSC copy) |
| SW1 TS-1187A | identical; contact pairs right | XKB Rev A0 (LCSC copy) |
| Y1, Y2 X322525MMB4SI | identical; pins 2 and 4 on GND | YXC YSX321SL, p 1 (LCSC copy) |
| J2 FTSH-105-01-L-DV-007-K-P-TR | pitch, pad width and pin order identical; pads are 2.40 mm long against Samtec's 2.79 mm, and reach 0.23 mm past the lead ends | Samtec footprint Rev H, p 1; drawing Rev FU, p 1 and 2 (LCSC copy) |
| D2, D3, D4 XL-1608 | pads cover the terminals; pad 1 is the cathode | XINGLIGHT, p 7 (LCSC copies) |
| Resistors, capacitors, FB1, FB2 | standard 0402, 0603 and 0805 bodies on KiCad's standard pads of the same size | UNI-ROYAL p 4, FH p 5, Yageo p 3 and 5, makers' size codes for Samsung and Murata |
| U1, U2, U3, U4 | within normal soldering tolerance; pin order right | TI p 3 and 22, STM32F767 p 227, LSM6DSO p 151, LAN8742A p 118 |

- F1 holds 1.0 A at 25 °C and 0.84 A at 40 °C, at up to 16 V (JDT Fuse, p 3 and 4). The real board current still has to be measured.

- Part numbers: all 70 parts now have a maker, a part number and an LCSC number, in the schematic and on the board (§1.3). The full list is in `IoT_Node_BOM.csv`.
- C18 and C19 are 2.2 uF X7R as the MCU asks (STM32F767 datasheet, Table 19). FB1 and FB2 carry 1.3 A at 85 °C (Murata JENF243A-0003AC-01, p 1).
- Low LCSC stock: J1 122, U2 180, J2 330 pieces.

- Ethernet impedance: about 99 ohm, from a 2D field calculation that includes the solder mask and the GND copper 0.2 mm to each side. The same method agrees with the Hammerstad-Jensen formula to 1.2 % on a single line. Stackup: PCBWay 4 layers, 1.6 mm, 1 oz, 7628 RC46%, 0.1855 mm, Dk 4.74, core 1.03 mm, Dk 4.6 (https://www.pcbway.com/multi-layer-laminated-structure.html, entry 1, read 2026-12-23).

## Not checked
- Ethernet impedance on a real board. PCBWay confirms the stackup after the order; thickness tolerance is ±10 %.
- Digi-Key, Mouser and Farnell stock: no API keys are set up. Stock and prices are from a copy of LCSC's catalogue, not live.
- The capacitance that the large ceramic capacitors (C1, C3, C9, C27) keep under voltage.
- RF: there is no radio or antenna on the board.
- Real supply currents and temperatures: these need a built board.
- Enclosure fit: no enclosure is given.
- The 3D view has no models for J3, L1 and SW1, so their heights and fit were not checked.

## Views
![Placement](images/01-placement.png)
![Top copper](images/02-top.png)
![Bottom copper](images/03-bottom.png)
![GND plane](images/04-gnd-plane.png)
![Power plane](images/05-power-plane.png)
![3D top](images/06-3d-top.png)
![3D bottom](images/07-3d-bottom.png)
