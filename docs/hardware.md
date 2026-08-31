# Hardware Design & Specifications

This document details the hardware architecture, circuit protection, interface schematics, and complete Bill of Materials (BOM) for the STM32 Industrial Edge Gateway (PCB v0.2.0).

---

## 1. Overview

The gateway hardware is an industrial-grade carrier board designed for high noise immunity, wide-input power tolerance, and deterministic field communication.

![PCB Model](images/pcb.jpg)

The board integrates:

* Dual-stage power supply (Buck regulator + low-dropout LDO)
* High-performance STM32 microcontroller core with SWD debugging
* 10/100 Mbps RMII Ethernet PHY with magnetics and ESD protection
* Transient-protected RS485 transceiver with fail-safe biasing
* MicroSD storage socket with SPI interface
* Multi-point diagnostic test headers and status LEDs

---

## 2. Schematic Architecture

![Schematic Diagram](images/schematic.jpg)

The hardware design is partitioned into modular Functional blocks in KiCad (`Hardware/STM32_Industrial_Edge_Gateway_v0.2.0/`):

1. **Power In & Regulation**: Surge clamping, reverse-polarity MOSFET, buck converter, and LDO.
2. **STM32 Processing Core**: Decoupling matrix, 8 MHz HSE crystal, and reset/boot logic.
3. **Ethernet Interface**: LAN8742A PHY, RMII bus routing, 25 MHz oscillator, and HR911105A RJ45.
4. **RS485 Transceiver**: MAX3485 line driver, SM712 asymmetrical TVS protection, and differential termination.
5. **Storage & Diagnostics**: MicroSD socket, status LEDs, and SWD programming headers.

---

## 3. Power Supply & Protection Stage

The power subsystem regulates industrial direct-current inputs down to stable 5V and 3.3V rails.

### Input Protection

* **Input Connector (`J1`)**: Standard 5.5 × 2.1 mm DC barrel jack accepting 9V–24V DC.
* **Overcurrent Protection (`F1`)**: 1A resettable / fast-acting fuse on the positive rail.
* **Overvoltage & Surge Suppression (`D1`)**: `SMAJ15A` unidirectional TVS diode clamping inductive spikes.
* **Reverse Polarity Protection (`Q1`)**: `AO3407A` P-channel MOSFET providing reverse voltage blocking with minimal voltage drop.

### Voltage Regulation

1. **5V Intermediate Rail (`U1`)**: `LM2596S-5` step-down switching regulator operating at 150 kHz.
   * Inductor (`L1`): 33 µH high-current power inductor.
   * Catch Diode (`D2`): `1N5824` Schottky barrier rectifier.
   * Capacitance: 680 µF input reservoir capacitor (`C1`), 220 µF output smoothing capacitor (`C2`).
2. **3.3V Logic Rail (`U2`)**: `TLV76733DRVR` high-PSRR, 1A low-dropout (LDO) regulator supplying the MCU, PHY, RS485 transceiver, and SD card.
3. **Noise Filtering**: High-frequency ferrite beads (`FL1`, `FL2`, `FL3` — `BLM18AG601SN1D`) isolate digital, analog, and Ethernet PHY power domains.

---

## 4. Microcontroller & Clock Subsystem

* **Core MCU (`U3`)**: STM32F407VGT6 ARM Cortex-M4 32-bit microcontroller (LQFP-100).
* **System Clock (`U4`)**: 8.000 MHz crystal oscillator in SMD3225 package with dual 18 pF load capacitors (`C19`, `C20`).
* **Decoupling Network**: Multiple 100 nF (`C5`–`C12`, `C16`, `C21`–`C23`, `C26`–`C28`, `C30`) and 1 µF / 2.2 µF bulk ceramic capacitors placed adjacent to each power pin.
* **Reset Circuit (`SW1`)**: Tactile momentary push button with 10 kΩ pull-up resistor (`R3`) and filtering capacitor.
* **Boot Selection (`J3`)**: 2-pin BOOT0 header with 10 kΩ pull-down resistor (`R2`).
* **Debug Header (`J2`)**: 5-pin 2.54 mm SWD header providing 3.3V, SWDIO, SWCLK, NRST, and GND.

---

## 5. Ethernet Subsystem (LAN8742A)

* **Ethernet PHY (`U5`)**: Microchip `LAN8742A` RMII 10/100 Mbps Ethernet transceiver.
* **PHY Reference Clock (`Y1`)**: 25.000 MHz crystal (`ABM8G-25.000MHZ-B4Y-T3`) with 22 pF load capacitors (`C17`, `C18`).
* **Magnetics & Connector (`J4`)**: `Hanrun HR911105A` RJ45 connector with internal 1:1 isolation transformers and link/activity LEDs.
* **ESD & Surge Suppression (`D3`)**: `SRV05-4` low-capacitance TVS array protecting the differential transmit and receive pairs.

---

## 6. RS485 / Modbus Physical Layer

* **Transceiver (`U6`)**: Analog Devices / Maxim `MAX3485ESA` 3.3V half-duplex RS485 transceiver.
* **Field Connection (`J5`)**: 2-pin pluggable screw terminal block for differential A and B lines.
* **Asymmetrical TVS Protection (`D4`)**: Semtech `SM712` SOT-23 TVS diode array designed for RS485 lines (-7V to +12V common-mode range).
* **Bus Termination (`R9`)**: 120 Ω precision line termination resistor across A and B lines.
* **Fail-Safe Biasing (`R7`, `R8`)**: 680 Ω pull-up and pull-down bias resistors ensuring defined bus state during idle.

---

## 7. MicroSD Storage Subsystem

* **Socket (`J6`)**: Hirose `DM3AT-SF-PEJM5` push-push microSD socket.
* **Bus Interface**: SPI1 bus (SCK, MISO, MOSI, CS) with 10 kΩ line pull-ups (`R10`, `R11`) and local 100 nF decoupling.

---

## 8. Status Indicators & Test Points

### Visual Diagnostics

* **Power LED**: Indicates active 3.3V logic rail.
* **Modbus LED (GPIOA3)**: Signifies Modbus bus polling status (Idle, Busy, OK, Error).
* **SD Card LED (GPIOC0)**: Signifies microSD disk activity and mount status.

### Test Point Headers

| Header | Designation | Monitored Signals |
| :--- | :--- | :--- |
| `J7` | USART1 Test Header | TX, RX, GND |
| `J8` | RS485 Test Header | RS485 A, RS485 B, GND |
| `J9` | SPI1 Test Header | SCK, MISO, MOSI, CS, GND |
| `J10` | Power Test Header | VIN, 5V, 3.3V, GND |
| `TP1`–`TP10` | PCB Test Points | Key internal voltage nodes and clock lines |

---

## 9. Bill of Materials (BOM)

| Designator | Qty | Part / Value | Package / Description |
| :--- | :--- | :--- | :--- |
| `U1` | 1 | `LM2596S-5` | TO-263-5 Step-Down Switching Regulator (5V) |
| `U2` | 1 | `TLV76733DRVR` | WSON-6 Low-Dropout Linear Regulator (3.3V, 1A) |
| `U3` | 1 | `STM32F407VGT6` | LQFP-100 32-bit ARM Cortex-M4 Microcontroller |
| `U4` | 1 | `8.000 MHz Crystal` | SMD3225 Main System Crystal Oscillator |
| `U5` | 1 | `LAN8742A` | QFN-24 RMII 10/100 Ethernet PHY |
| `U6` | 1 | `MAX3485ESA` | SOIC-8 3.3V Half-Duplex RS485 Transceiver |
| `Y1` | 1 | `ABM8G-25.000MHZ-B4Y-T3` | SMD3225 25.000 MHz PHY Reference Crystal |
| `Q1` | 1 | `AO3407A` | SOT-23 P-Channel MOSFET (Reverse Polarity Protection) |
| `D1` | 1 | `SMAJ15A` | DO-214AC (SMA) 15V Unidirectional TVS Diode |
| `D2` | 1 | `1N5824` | DO-201AD 5A Schottky Barrier Rectifier |
| `D3` | 1 | `SRV05-4` | SOT-23-6 Low-Capacitance Ethernet TVS Diode Array |
| `D4` | 1 | `SM712` | SOT-23 Asymmetrical RS485 TVS Diode Array |
| `F1` | 1 | `1A Fuse` | 1206 / Resettable Fuse |
| `L1` | 1 | `33 µH` | High-Current Shielded Power Inductor |
| `FL1, FL2, FL3` | 3 | `BLM18AG601SN1D` | 0603 Ferrite Bead 600 Ω @ 100 MHz |
| `C1` | 1 | `680 µF` | Radial / SMD Aluminum Electrolytic Capacitor (35V) |
| `C2` | 1 | `220 µF` | Radial / SMD Aluminum Electrolytic Capacitor (16V) |
| `C3, C4, C13, C25` | 4 | `1 µF` | 0603 Ceramic Capacitor |
| `C5–C12, C16, C21–C23, C26–C28, C30` | 16 | `100 nF` | 0603 Decoupling Ceramic Capacitor |
| `C14, C15` | 2 | `2.2 µF` | 0603 Ceramic Capacitor |
| `C17, C18` | 2 | `22 pF` | 0603 Ceramic Load Capacitor (PHY Crystal) |
| `C19, C20` | 2 | `18 pF` | 0603 Ceramic Load Capacitor (MCU Crystal) |
| `C24` | 1 | `470 pF` | 0603 Ceramic Capacitor |
| `C29` | 1 | `10 µF` | 0805 Ceramic Capacitor |
| `R1` | 1 | `100 kΩ` | 0603 Thick Film Resistor |
| `R2, R3, R10, R11` | 4 | `10 kΩ` | 0603 Thick Film Resistor |
| `R4` | 1 | `12.1 kΩ` | 0603 1% Precision Resistor |
| `R5, R6, R12–R18` | 9 | `330 Ω` | 0603 LED Current-Limiting Resistor |
| `R7, R8` | 2 | `680 Ω` | 0603 Fail-Safe Bus Bias Resistor |
| `R9` | 1 | `120 Ω` | 0603 1% Bus Termination Resistor |
| `SW1` | 1 | `Tactile Switch` | SMD Momentary Push Button |
| `J1` | 1 | `DC Barrel Jack` | 5.5 × 2.1 mm PCB Power Jack |
| `J2` | 1 | `SWD Header` | 1×5 2.54 mm Pin Header |
| `J3` | 1 | `BOOT0 Header` | 1×2 2.54 mm Pin Header with Jumper |
| `J4` | 1 | `Hanrun HR911105A` | Horizontal RJ45 with Integrated Magnetics |
| `J5` | 1 | `Terminal Block` | 2-Pin 3.81/5.08 mm Pluggable Terminal Block |
| `J6` | 1 | `DM3AT-SF-PEJM5` | Push-Push MicroSD Card Socket |
| `J7` | 1 | `USART1 Header` | 1×3 2.54 mm Test Point Header |
| `J8` | 1 | `RS485 Header` | 1×3 2.54 mm Test Point Header |
| `J9` | 1 | `SPI1 Header` | 1×5 2.54 mm Test Point Header |
| `J10` | 1 | `Power Header` | 1×4 2.54 mm Test Point Header |
| `TP1–TP10` | 10 | `Test Points` | Surface Mount Test Point Loops |
