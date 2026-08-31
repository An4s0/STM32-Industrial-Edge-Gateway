# STM32 Industrial Edge Gateway

An embedded environmental monitoring and edge computing gateway using STM32, Modbus RTU, and lwIP Ethernet.

The gateway acquires real-time environmental measurements from an industrial air quality sensor over RS485, processes particulate and atmospheric metrics, computes the US Air Quality Index (AQI), logs historical data to local microSD storage, and serves a live web dashboard over Ethernet.

> **Note**: This system operates as a **self-contained industrial edge appliance**. It polls RS485 field instrumentation, calculates EPA AQI indices, logs historical records to microSD storage, and serves real-time dashboards over Ethernet without requiring cloud connectivity, external servers, or internet access.

---

## System Architecture

![System Architecture](docs/images/system_architecture.png)

The hardware and firmware operate as a unified pipeline: field sensors are polled periodically over RS485, data is normalized and evaluated on the Cortex-M processor, records are stored locally via FatFs, and dynamic web pages are served to local clients over Ethernet.

---

## Key Features

- **Modbus RTU Field Acquisition**: Polls 7 environmental registers (temperature, humidity, atmospheric pressure, PM1, PM2.5, PM10) and epoch timestamps over half-duplex RS485 using Modbus function codes `0x04` (Input Registers) and `0x03` (Holding Registers) with 16-bit CRC validation.
- **US EPA AQI Calculation Engine**: Implements piecewise linear interpolation across PM2.5 and PM10 breakpoint tables according to US EPA standards, selecting the maximum risk index in real time.
- **Embedded HTTP Web Server**: Built on the lightweight IP (lwIP) stack with Server-Side Includes (SSI) to dynamically inject live telemetry directly into HTML responses.
- **Local MicroSD Datalogging**: Persists time-stamped environmental records in CSV format (`data.csv`) on FAT32 microSD storage using FatFs with automatic header generation and robust error recovery.
- **Industrial Hardware & Protection**: Custom PCB with wide DC input (LM2596S buck converter + TLV76733 LDO), LAN8742A RMII Ethernet PHY with HR911105A integrated magnetics, MAX3485 RS485 transceiver, and TVS diode surge protection (SMAJ15A, SM712, SRV05-4).
- **Real-Time Web Dashboard**: Responsive dark-mode console (`web/air_quality_monitor.html`) featuring bilingual English/Arabic localization, EPA color-coded AQI badges, and periodic 10-second meta-refresh.
- **Diagnostic Status Indication**: Dedicated LED signaling for Modbus polling status and SD card activity (Idle, Busy/Blinking, OK/Pulse, Error/Solid).
- **Air-Gapped & Offline Operation**: Operates 100% locally with zero cloud dependencies, ensuring data privacy and high reliability in harsh industrial environments.

---

## Live Web Dashboard

![Web Dashboard](docs/images/dashboard.jpg)

The embedded web interface provides operators with live visual telemetry, AQI risk categories according to EPA breakpoints, and instantaneous bilingual switching between English and Arabic.

---

## Supported Protocols & Interfaces

| Subsystem / Interface  | Protocol / Standard        | Hardware / Controller       | Monitored Fields & Parameters                                                       |
| :--------------------- | :------------------------- | :-------------------------- | :---------------------------------------------------------------------------------- |
| **Field Bus**          | Modbus RTU (FC04, FC03)    | MAX3485 / UART4 (RS485)     | Temperature, Humidity, Pressure, PM1.0, PM2.5, PM10, Unix Epoch Timestamp           |
| **Local Network**      | HTTP / IPv4 / TCP          | LAN8742A PHY / RMII / lwIP  | Live Web Dashboard, Dynamic SSI Tag Substitution (`<!--#tag-->`)                    |
| **Storage Engine**     | FAT32 / SPI (FatFs)        | MicroSD Socket / SPI1       | CSV Historical Logging (`data.csv`), Auto-Header Generation, Error Handling         |
| **Analytics Engine**   | US EPA AQI Standard        | STM32 Cortex-M Core         | Piecewise Linear Interpolation, PM2.5/PM10 Breakpoint Matching                      |
| **Power & Protection** | Industrial 9–24V DC Input  | LM2596S + TLV76733          | Reverse Polarity (AO3407A), TVS Protection (SMAJ15A, SM712, SRV05-4)                |

---

## Documentation

Comprehensive project documentation is available in the `docs/` directory:

- [**System Architecture**](docs/architecture.md): Firmware pipeline, peripheral initialization, lwIP HTTPd integration, FatFs datalogging, and SSI templating.
- [**Modbus & AQI Specifications**](docs/modbus-aqi.md): Modbus register maps, CRC-16 implementation, polling state machine, EPA AQI breakpoint tables, and interpolation formulas.
- [**Hardware Design & BOM**](docs/hardware.md): Power regulation stages, MCU pinout, Ethernet PHY routing, RS485 transceiver termination, TVS surge protection, and complete PCB Bill of Materials.
