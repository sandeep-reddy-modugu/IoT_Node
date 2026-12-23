# IoT_Node

A small STM32F7 board with wired Ethernet and a motion sensor, powered over USB-C. Designed in KiCad 10.

![3D view of the board](docs/IoT_Node_routed_3D.png)

> **Status:** v0.1 prototype. The design passes KiCad's electrical and board checks, but no board has been built or tested yet.

## Specifications

| | |
|---|---|
| Microcontroller | STM32F767VIT6 (LQFP-100), 25 MHz crystal |
| Ethernet | 10/100 Mbit/s, LAN8742AI PHY over RMII, HR911105A jack with built-in magnetics |
| Motion sensor | LSM6DSO, 6 axes (accelerometer and gyroscope), over SPI |
| Power input | 5 V from USB-C, power only (no USB data), with a resettable fuse and surge protection |
| 3.3 V supply | TLV62569 buck regulator, 2 A maximum |
| Programming | 10-pin 1.27 mm SWD connector (J2) |
| Controls and lights | Reset button, power LED, two status LEDs |
| Board | 80 x 50 mm, 4 layers, 1.6 mm, four M3 mounting holes |
| Parts | 70, all on the top side |

## Pin connections

Use these when you set up the firmware.

| Function | Signal | STM32 pin |
|---|---|---|
| Motion sensor (SPI) | SCK | PE2 |
| | MISO | PE5 |
| | MOSI | PE6 |
| | Chip select | PE4 |
| | Interrupt 1 / 2 | PE3 / PE1 |
| Ethernet (RMII) | REF_CLK | PA1 |
| | MDIO / MDC | PA2 / PC1 |
| | CRS_DV | PA7 |
| | RXD0 / RXD1 | PC4 / PC5 |
| | TX_EN | PB11 |
| | TXD0 / TXD1 | PB12 / PB13 |
| | PHY reset | PB10 |
| Status LEDs | 1 / 2 | PD12 / PD14 |
| SWD | SWDIO / SWCLK / SWO | PA13 / PA14 / PB3 |

The PHY makes the 50 MHz RMII clock, so its interrupt pin is not available.

## Project files

| Path | Contents |
|---|---|
| `IoT_Node.kicad_pro` | The KiCad project: open this one |
| `*.kicad_sch`, `IoT_Node.kicad_pcb` | Schematic sheets and board |
| `IoT_Node.kicad_sym` | Symbol for the LSM6DSO |
| `IoT_Node_BOM.csv` | Parts list with prices and LCSC numbers |
| `docs/` | Schematic PDF, block diagram, 3D picture |
| `order/` | Files and settings for ordering from PCBWay |
| `design-requirements.md` | Requirements and design decisions |
| `design-review/` | Layout review and open points |
| `kibot_yaml/`, `kibot_resources/`, `Templates/`, `Logos/` | Settings for the automatic documents |

## Ordering the board

1. Upload `order/IoT_Node_gerbers.zip` to PCBWay.
2. Choose the settings in `order/Order_settings.txt` and paste its note into the order remarks. The Ethernet tracks depend on the layer build it asks for.
3. For assembly, also send the parts list, position file and assembly drawing from `order/`.

If you change the board, make the files in `order/` again. The pipeline does not update them.

## Known limits of v0.1

- A strong surge on the 5 V input can get past the protection and damage the regulator. Use a good USB supply. A later version needs a regulator with a higher input rating.
- The two lines in each Ethernet pair differ in length, by up to 7 mm. This is accepted for 10/100 Mbit/s.
- There are no test points for 5 V, 3.3 V or GND.

## Automatic documents

GitHub Actions runs on every push to `main` or `dev`, using KiCad 10. In the current `DRAFT` mode it makes the schematic PDF, netlist and parts lists, then commits them to the same branch. To also make the board files and run the checks, set `kibot_variant` to `CHECKED` in `.github/workflows/ci.yaml`.

This README is made from `kibot_resources/templates/readme.txt` on each run, so **edit that file, not `README.md`**.

### Run it on Windows

You need Docker Desktop. From the project folder:

```bat
kibot_resources\scripts\docker_kibot_windows.bat
```

This opens a Linux shell with your user folder in it. Go to the project there and run:

```bash
./kibot_launch.sh -v DRAFT
```

Use `./kibot_launch.sh --help` to see the other options.

## License

MIT, see `LICENSE`. The project is based on a KiCad template by Nguyen Vincent.
