# Smart Room Environment Monitor PCB

A custom-designed PCB for monitoring room environmental conditions using an ESP32 microcontroller and I²C-based sensors and display.

## Overview

The Smart Room Environment Monitor is an embedded hardware project designed to monitor environmental parameters such as temperature, humidity, and atmospheric pressure.

The PCB integrates an ESP32 module, a BME280 sensor interface, and an OLED display interface into a compact board. It is designed using KiCad with the goal of creating a practical, manufacturable embedded system.

## Features

- ESP32-based microcontroller design
- BME280 environmental sensor interface
- 0.96-inch I²C OLED display interface
- USB-C 5V power input
- 3.3V voltage regulation
- Reset and Boot buttons
- UART programming header
- Dedicated I²C communication connections
- Custom PCB layout and Gerber manufacturing files

## Hardware Components

| Component | Purpose |
|---|---|
| ESP32-WROOM-32 | Main microcontroller |
| BME280 | Temperature, humidity and pressure sensing |
| 0.96-inch OLED | Environmental data display |
| AMS1117-3.3 | 3.3V voltage regulator |
| USB-C connector | Power input |
| Capacitors | Power supply filtering |
| Resistors | Pull-up and control circuits |
| Push buttons | Reset and boot control |
| UART header | Programming and debugging |

## Communication

The BME280 sensor and OLED display share the I²C communication bus.

| ESP32 GPIO | Function |
|---|---|
| GPIO 21 | I²C SDA |
| GPIO 22 | I²C SCL |
| GPIO 1 | UART TX |
| GPIO 3 | UART RX |

## PCB Design

The PCB was designed using **KiCad**.

Design details:

- Board dimensions: 71 mm × 60 mm
- Two-layer PCB design
- Front copper (F.Cu)
- Back copper (B.Cu)
- Bottom-layer GND copper zone
- ESP32 antenna clearance area
- Custom component placement and routing

## Project Files

```text
Smart-Room-Environment-Monitor/
│
├── SmartRoom.kicad_pro
├── SmartRoom.kicad_sch
├── SmartRoom.kicad_pcb
│
├── Gerber/
│   ├── Copper layer files
│   ├── Solder mask files
│   ├── Silkscreen files
│   ├── Board outline
│   └── Drill files
│
├──Images/
    ├──PCB.png
    ├──3D.png
    ├──schematic.png
├── .gitignore
└── README.md
```



## Design Workflow

1. Created the circuit schematic in KiCad.
2. Assigned footprints to the components.
3. Imported footprints into PCB Editor.
4. Arranged components on the PCB.
5. Defined the board outline.
6. Routed PCB connections.
7. Added a GND copper zone.
8. Ran Design Rules Check (DRC).
9. Generated Gerber and drill files.

## Tools Used

- KiCad — Schematic and PCB design
- Git — Version control
- GitHub — Project hosting

## Project Status

**PCB Design:** Completed

**Gerber Generation:** Completed

**Physical PCB Fabrication:** Pending

**Hardware Assembly and Testing:** Pending

## Future Improvements

- Manufacture and assemble the PCB.
- Test the ESP32 power supply and programming interface.
- Integrate the BME280 sensor and OLED display.
- Develop ESP32 firmware.
- Display real-time environmental measurements.
- Add Wi-Fi-based monitoring.

## Author

**Janarthanan JS**

Engineering Student | Embedded Systems & PCB Design

## License

This project is available for educational and personal learning purposes.
