# STM32 Industrial Edge Gateway - PCB BOM

## 1. Power Supply

### Power Input
- DC Barrel Jack (5.5 × 2.1mm)

### Protection
- 1A Fuse
- TVS Diode: SMAJ15A
- Reverse Polarity Protection: AO3407A

### Voltage Regulation
- Buck Converter: LM2596S-5 (Input → 5V)
- Inductor: 33µH
- Schottky Diode: 1N5824
- Input Capacitor: 680µF
- Output Capacitor: 220µF

- LDO: TLV76733DRVR (5V → 3.3V)
- Input Capacitor: 1µF
- Output Capacitor: 1µF

### Power Filtering
- Ferrite Beads: BLM18AG601SN1D ×3

### Indicators
- Power LED

---

## 2. STM32 MCU Core

### Microcontroller
- STM32F407VGT6

### Clock
- HSE Crystal: SMD3225 (8MHz)
- 18pF Load Capacitors ×2

### Power Filtering
- 100nF Decoupling Capacitors
- 1µF Decoupling Capacitors
- 2.2µF Bulk Capacitors
- VDDA Ferrite Bead

### Boot Configuration
- BOOT0 Jumper
- 10kΩ BOOT0 Pull-down Resistor

### Reset Circuit
- Push Button
- 10kΩ Pull-up Resistor

### SWD Debug Interface
- SWD Header
  - 3.3V
  - SWDIO
  - SWCLK
  - NRST
  - GND

---

## 3. Ethernet Interface

### Ethernet PHY
- LAN8742A

### PHY Clock
- 25MHz Crystal: Abracon ABM8G
- 22pF Load Capacitors ×2

### Ethernet Connector
- RJ45 with Integrated Magnetics
  - HanRun HR911105A

### Protection
- Ethernet TVS: SRV05-4

### Support Components
- Bias / Configuration Resistors
- Decoupling Capacitors
- Ferrite Bead

---

## 4. RS485 / Modbus RTU

### Transceiver
- MAX3485ESA

### Connector
- 2-Pin Terminal Block
  - A
  - B

### Protection
- RS485 TVS: SM712

### Bus Components
- 120Ω Termination Resistor
- Bias Resistors (680Ω)

### Indicator
- Modbus LED

---

## 5. microSD Storage

### Connector
- Hirose DM3AT microSD Socket

### Support Components
- Pull-up Resistors
- 100nF Decoupling Capacitor

### Indicator
- SD Activity LED

---

## 6. Test & Programming

### Debug Interface
- SWD Header

### Test Points
- USART1
- RS485
- SPI1
- Power Rails