# ESP32-S3 Touch Thermostat

A wall-mounted touchscreen thermostat for a home gas boiler, designed from scratch: a custom ESP32-S3 board powered from 230 V mains, a plug-in display, a separate air sensor board and a 3D-printable enclosure for the standard Italian 503 wall box.

![Concept render of the thermostat on the wall](docs/images/render-front.jpg)

**Personal project by Salvatore Nisticò · December 2026 · work in progress.** The design of the board (rev 0.7) is finished. The boards have not been ordered yet, so nothing has been built or measured: every picture here is a render or a screenshot, not a photo.

This repository is a **showcase**. It presents the project with text and pictures; design files, firmware and simulations are not published.

## What it does

It replaces an existing wall thermostat and switches the boiler through a relay contact. Schedule, control loop and clock run on the device, so it is designed to work without a network connection.

The control logic follows six rules, in order of precedence:

1. **Sensor fault: boiler off.** If the sensor stops answering, the relay opens.
2. **Off means frost protection only.** It holds 7 °C and ignores schedule and buttons.
3. **Boost lasts one hour.** Comfort + 1 °C, then back to the schedule. A second tap cancels it.
4. **Plus and minus last until the next schedule change.**
5. **Hold locks the chosen temperature** until it is released.
6. **Otherwise the schedule rules.** Two day groups (Mon–Fri, Sat–Sun), up to three comfort slots per day.

The boiler turns on 0.3 °C below the target and off 0.2 °C above it, with at least 3 minutes between two relay switches.

## Interface

| | |
|---|---|
| ![Home screen](docs/images/screen-home.png) | ![Boost active](docs/images/screen-boost.png) |
| Home: room temperature, target, boiler state | Boost: one hour at comfort + 1 °C |
| ![Manual change](docs/images/screen-manual.png) | ![Schedule editor](docs/images/screen-schedule.png) |
| Manual change, until the next slot or on hold | Schedule editor |

These screenshots come from the browser prototype used to define the behaviour before writing the firmware. The interface is in Italian; the values shown are examples.

## The board

![Back of the board, rev 0.7](docs/images/board-back.png)

![Perspective view of the board, rev 0.7](docs/images/board-perspective.png)

*KiCad 3D view of rev 0.7. The sensor board at the top snaps off. Some parts have no 3D model and appear only as an outline or pads, such as the power supply (PS1), the fuse (F1), the USB-C connector (J3) and the supercapacitor (C11).*

Two layers, 98 × 55.5 mm. It sits behind the display on 11 mm nylon standoffs, with the components facing the wall.

| Block | Main part |
|---|---|
| Microcontroller | ESP32-S3-WROOM-1-N16R8 |
| Display | 3.5" IPS 320 × 480 module with capacitive touch, on a 14-pin header |
| Air sensors | Sensirion SHT40 (temperature, humidity) and STCC4 (CO2), on the snap-off board |
| Power | Mean Well IRM-05-5 (230 V to 5 V), AP63203 buck converter (3.3 V) |
| Boiler output | Omron G5NB relay |
| Clock | Micro Crystal RV-3028-C7 with supercapacitor backup |
| Reset | TLV803S voltage supervisor |
| Mains protection | 1 A slow-blow fuse and varistor |

```mermaid
flowchart LR
    MAINS["230 V mains"] --> PROT["Fuse + varistor"] --> PSU["Isolated supply<br/>5 V"]
    USB["USB-C<br/>programming"] --> V5(["+5 V"])
    PSU --> V5
    V5 --> BUCK["Buck converter<br/>3.3 V"] --> MCU["ESP32-S3"]
    V5 --> LCD["Touch display"]
    MCU <--> LCD
    MCU <--> RTC["Clock + backup"]
    SENS["Sensor board<br/>temperature, humidity, CO2"] --> MCU
    MCU --> RELAY["Relay"] --> BOILER["Boiler contact"]
```

## Design choices

- **Mains and low voltage kept apart.** 230 V is on one side of the board and low voltage on the other, with a band between them that no trace crosses.

  | Copper-to-copper distance in the layout | Measured in the file | Design rule |
  |---|---|---|
  | 230 V to low voltage | 7.25 mm | 6 mm |
  | Mains to boiler contact | 6.05 mm | 6 mm |
  | Live to neutral | 3.08 mm | 3 mm |

  This is a geometric check on the design file against commonly used values. It is not a safety certification.
- **A supervisor on the reset line.** Checking the circuit before production showed that the usual resistor and capacitor network may not reset the chip cleanly after a short supply dropout. A voltage supervisor was added before ordering any board.
- **A display that can be replaced.** The touch module pulls its I2C lines up to 5 V, above what the ESP32-S3 accepts. A level shifter on the board solves it, so the module stays unmodified and a spare plugs straight in.
- **Sensors away from the heat.** They sit on their own small board, in a separate vented chamber at the bottom of the enclosure, connected by a cable. Only temperature drives the boiler.
- **A clock that survives blackouts.** A supercapacitor keeps the time when the mains is off.

## The enclosure

| | |
|---|---|
| ![Exploded view](docs/images/enclosure-exploded.png) | ![Cover removed](docs/images/enclosure-open.png) |
| Base, board, insulating shield (yellow), display, cover | Cover removed: sensor chamber at the bottom left |
| ![Base](docs/images/enclosure-base.png) | ![Inside of the cover](docs/images/enclosure-cover-inside.png) |
| Base, with the openings for the wall-box wiring | Inside of the cover, with the vents |

Three plastic parts, about 124 × 88 mm, 28 mm out from the wall. An insulating shield separates the 230 V area from the display, and the cover opens only with a screwdriver. The model fits the rev 0.7 board on paper; it has not been printed or tried on a real wall box.

| | |
|---|---|
| ![Concept render, side view](docs/images/render-side.jpg) | ![Concept render from below](docs/images/render-vents.jpg) |

*Concept renders made earlier in the project. The overall shape and size are the same, but details such as the vents differ from the current model above.*

## Status

- [x] Control logic defined and tried in a browser prototype
- [x] Schematic and PCB layout, rev 0.7
- [x] First version of the enclosure model
- [ ] Firmware: control logic, sensor and clock drivers written, not yet run on a board; screens and network still to do
- [ ] Boards ordered and assembled
- [ ] Bring-up and measurements on real hardware
- [ ] Enclosure printed and installed

## Tools

KiCad 10 (schematic and PCB) · LTspice and MATLAB (circuit checks) · ESP-IDF and LVGL (firmware) · CadQuery (enclosure) · Blender (concept renders)

## Safety

This device connects to 230 V mains. It is a personal design, not certified and not yet tested on real hardware. Do not build it from this page.

## Rights

© 2026 Salvatore Nisticò. All rights reserved: text and pictures are shown for portfolio purposes and are not licensed for reuse.
