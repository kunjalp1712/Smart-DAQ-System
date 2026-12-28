# Smart DAQ System – 4-Layer PCB Design

## Project Overview

The Smart Data Acquisition (DAQ) System is an embedded hardware project designed using KiCad. It integrates a microcontroller, analog signal conditioning circuits, an external ADC and wireless communication module on a four-layer PCB.

The design focuses on integrating multiple hardware subsystems into a single PCB.

## Hardware Architecture

### 1. Power Management and USB Interface
- USB Type-C connector
- USBLC6-2SC6 protection IC
- AP2112K-3.3 voltage regulator
- Power filtering and decoupling capacitors

### 2. Main Microcontroller
- STM32G431CBT6
- External crystal circuit
- Reset and BOOT0 circuitry
- SWD programming and debugging interface
- UART and I2C interfaces

### 3. Analog Front End
- MCP6004 quad operational amplifier
- INA180A1 current-sense amplifier
- BAT54S protection diodes
- SMAJ33CA and SMAJ15A protection devices
- Analog input conditioning and buffering

### 4. Analog-to-Digital Conversion
- ADS1115 external ADC
- Four analog input channels
- I2C communication interface
- ADC alert output

### 5. Wireless Communication
- ESP32-C3-WROOM-02
- UART communication with STM32
- Reset and boot control circuitry
- Antenna keep-out area

## PCB Design

- Designed using KiCad.
- Four-layer PCB architecture.
- Component placement and signal routing.
- Analog and digital supply connections.
- Test points for debugging and measurement.
- Four mounting holes.

### PCB Layer Stackup

1. F.Cu – Top Copper
2. In1.Cu – Inner Layer 1
3. In2.Cu – Inner Layer 2
4. B.Cu – Bottom Copper

## Design Tools

- KiCad – Schematic capture and PCB layout
- Electronic component datasheets – Component selection and reference

## Repository Contents

- Hardware schematics
- Four-layer PCB layout
- PCB 3D renders
- Individual copper layer views

## Current Project Status

PCB schematic and four-layer PCB layout design completed. Hardware fabrication, assembly and functional validation are not yet documented.

## Author

Kunjal Parmar
