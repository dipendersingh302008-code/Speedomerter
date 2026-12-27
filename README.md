# Bicycle Speedometer

### Custom ATtiny85-Based Speedometer with OLED Display

Speedometer is a compact wireless bicycle speedometer PCB project
designed to measure bicycle speed and surrounding temperature.
## Demo Link

▶️ [View Interactive PCB Design on EasyEDA](https://easyeda.com/editor#project_id=6ccb43400281472aa94972da01711578)

## Lapse Link

▶️ [Development Timelapse](https://lapse.hackclub.com/timelapse/3O_rOykn_ElA)

## Project

### 3D PCB Representation

![Speedometer 3D PCB](image/3d.png)

### PCB Layout

![Speedometer PCB Layout](image/layout.png)

### Circuit Schematic

![Speedometer Circuit Schematic](image/semathic.png)

## Repository Structure

| Folder/File | Description |
|---|---|
| BOM file/ | Bill of Materials |
| Gerber File/ | PCB manufacturing files |
| image/ | PCB layout, schematic and 3D representation |
| OBJ and STEP file/ | Intended 3D model archive |
| Pick and Place File/ | Component placement data |
| Source File/ | Editable PCB design and SVG file |
| README.md | Project documentation |

## Bill of Materials (BOM)

| Component | Designator | Quantity | Supplier Part | Unit Price (USD) |
|---|---|---:|---|---:|
| 2.2uF Capacitor | C1 | 1 | C3849516 | $0.232 |
| 4.7uF Capacitor | C2 | 1 | C6133482 | $0.201 |
| 1uF Capacitor | C3,C4,C5 | 3 | C696368 | $0.536 |
| 10uF Capacitor | C6 | 1 | C5775688 | $0.216 |
| 10nF Capacitor | C7,C13 | 2 | C24028913 | $0.561 |
| 1uF Capacitor | C8 | 1 | C3900824 | $0.055 |
| 100nF Capacitor | C9 | 1 | C282731 | $0.008 |
| 10nF Capacitor | C10,C11 | 2 | C6117827 | $0.077 |
| 47uF Capacitor | C12 | 1 | C3878435 | $0.141 |
| 1N4148WS Diode | D1 | 1 | C2128 | $0.010 |
| 1N5819WS Diode | D2,D3,D4 | 3 | C440261 | $0.034 |
| 3mm Green LED | D5 | 1 | L20325-ND | N/A |
| 7.62mm 3-Pin Connector | P1,P2 | 2 | C9900001971 | N/A |
| FS8205A MOSFET | Q2 | 1 | C16052 | $0.187 |
| 390kΩ Resistor | R1 | 1 | C245422 | $0.004 |
| 4.7kΩ Resistor | R2 | 1 | C245341 | $0.004 |
| 68.1kΩ Resistor | R5,R6 | 2 | C49653659 | $0.003 |
| 10kΩ Resistor | R7,R8,R14,R15 | 4 | C49654266 | $0.003 |
| 1.2Ω Resistor | R9 | 1 | C49653241 | $0.004 |
| 2kΩ Resistor | R10 | 1 | C19678495 | $17.335 |
| 100 Resistor | R11 | 1 | C9900046372 | N/A |
| 14.3kΩ Resistor | R13 | 1 | C47116066 | $0.148 |
| TR0805D16K5P0510 | Y,YY | 2 | C153389 | N/A |
| 1kΩ Resistor | R3,R4,R16 | 3 | N/A | N/A |
| 56kΩ Resistor | R12 | 1 | C9900046372 | N/A |
| SMD Push Button | SW1,SW2 | 2 | C9900011115 | N/A |
| TP4056 Battery Charger | U1 | 1 | C16581 | $0.185 |
| 93AA86C-ISN | U2 | 1 | N/A | N/A |
| DW01A-G Protection IC | U3 | 1 | C61503 | $0.078 |
| H34A RF Module | U4,U7 | 2 | N/A | N/A |
| MKA-10110 Reed Switch | U5 | 1 | C92643 | N/A |
| AD7415ART-1500RL7 | U6 | 1 | C3663123 | $1.745 |
| BME280 Environmental Sensor | U8 | 1 | C92489 | $11.793 |
| OLED Display | U9 | 1 | C9900207148 | N/A |
| Micro USB Connector | USB1 | 1 | C386745 | $0.074 |
| XC6206P332MR Voltage Regulator | XC6206P1MR,XC6206P332MR | 2 | C5446 | $0.126 |

**Total Component Quantity: 53**

## How to Download the PCB Design

### 1. Download the Repository

- Click the Code button.
- Select Download ZIP.
- Extract the downloaded repository.

### 2. Access the PCB Design Files

The editable PCB design files are available in the
Source File folder.

[View PCB Design Files](Source%20File/)

### 3. Access the Gerber Files

The PCB manufacturing files are available in the
Gerber File folder.

[View Gerber Files](Gerber%20File/)

### 4. Access the Pick and Place Files

The component placement data is available in the
Pick and Place File folder.

[View Pick and Place Files](Pick%20and%20Place%20File/)

### 5. View the PCB Design

The editable PCB design can be viewed using EasyEDA.

[Open Project in EasyEDA](https://easyeda.com/editor#project_id=6ccb43400281472aa94972da01711578)
