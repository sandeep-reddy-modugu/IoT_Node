# IoT_Node design requirements

Status: **user said to go ahead with the schematic** (2026-12-23). Lines marked assumed are still open to change.

Each line is marked **given** (from the user), **chosen** (picked by Claude at the user's request) or **assumed** (a default, open to change).

## 1. Function and electrical
- Board with an STM32F7 microcontroller, a wired Ethernet port and an on-board IMU: **given**
- Power input: 5 V from USB-C: **given**
- USB-C is for power only, no USB data: **assumed**
- Logic supply: one 3.3 V rail: **assumed**
- Microcontroller: STM32F767VIT6, LQFP-100: **chosen**
- Ethernet: 10/100 Mbit/s, LAN8742AI PHY over RMII, RJ45 with built-in magnetics: **chosen**
- IMU: LSM6DSOTR, 6-axis, on its own SPI bus with two interrupt lines: **chosen**
- SWD programming header, reset button, status LEDs: **assumed**
- No wireless, battery, Power over Ethernet, microSD or CAN: **assumed**

## 2. Size and outline
- 80 x 50 mm, 1 mm corner radius, no enclosure to fit: **approved with the block plan** (2026-12-23)

## 3. Layers and layout
- 4 layers with a solid GND plane: **assumed** (the template has 6)
- Parts on the top side only: **assumed**
- RJ45 and USB-C on board edges, facing out: **assumed**

## 4. Temperature
- Indoor, 0 to 40 °C around the board: **assumed**

## 5. Cost, quantity, fab and assembly
- Prototype, a few boards, PCBWay standard price: **assumed** (the template's rules are for PCBWay)
- Assembly method: **open**. The IMU (LGA-14) and PHY (QFN-24) have pads underneath, so they need hot air, a reflow oven or factory assembly.

## 6. Mechanics
- Four M3 mounting holes at the corners, 1.6 mm board: **assumed**

## 7. Environment and standards
- Normal indoor use, no special standard: **assumed**

## 8. User notes and files
- "IMU can be of any type, so choose according to your convenience."
- No files attached.

## 9. Design decisions
- Done: 4 layers, 1 oz copper (L1 signals, L2 GND, L3 power, L4 signals), and `IoT_Node.kicad_dru` rewritten to match. Net classes and via sizes are set in Board Setup: signals 0.15 mm, power 0.5 mm, Ethernet pairs 0.20 mm wide with a 0.24 mm gap (about 99 ohm).
- Placement follows the agreed block plan. Pads of neighbouring parts are at least 0.5 mm apart, for factory assembly.
- Mounting holes H1-H4 are plated and on GND. They exist on the board only, not in the schematic.
- U4 thermal vias enlarged from 0.2 to 0.3 mm holes on the board, to stay at standard price. Updating U4 from the library would undo this.
- Stackup: PCBWay 4 layers, 1.6 mm, 1 oz inner and outer, 7628 RC46% (0.1855 mm, Dk 4.74), core 1.03 mm (Dk 4.6). Order with this stackup; the Ethernet pair widths depend on it.
- Done: MCU, IMU, Ethernet and Power each have their own sheet file. The two old "Section" sheets are removed.
- USB-C needs its own pull-down resistor on each CC pin so a charger supplies 5 V.
- Route the Ethernet TX and RX pairs as 100 ohm differential pairs, short, over unbroken GND.
- Place the IMU away from the regulator, the board edges, the mounting holes and the connectors, to limit heat and board stress.
- 3.3 V regulator: TLV62569 buck, 2 A maximum, set to 3.32 V. A buck is used so the 5 V to 3.3 V drop does not turn into heat.
- Both 25 MHz crystals: 10 pF type (X322525MMB4SI) with 12 pF load capacitors. The 12 pF type needed more oscillator gain than the MCU guarantees in the worst case.
- 499 ohm in series with the PHY's XTAL2 pin: its datasheet requires it for 100 uW crystals.
- The PHY makes the 50 MHz RMII clock (LED2/nINTSEL pulled low), so its interrupt pin is not available.
- Symbols and footprints come from KiCad's own libraries. `IoT_Node.kicad_sym` holds the LSM6DSO, which KiCad does not include.
- Routed 2026-12-23. The 3.3 V plane has a separate +3V3_ETH area under the PHY and jack, fed through FB2. Fiducials FID1-FID3 exist on the board only.
- Accepted for the prototype by the user (2026-12-23): the surge diode D1 can let 9.2 V through, above U1's 6 V input limit. Change U1 to a regulator with a higher input rating before any later version.
