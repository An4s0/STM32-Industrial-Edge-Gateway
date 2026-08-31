# System Architecture

This document gives a high-level overview of the software and system architecture of the STM32 Industrial Edge Gateway.

---

## 1. Overview

The gateway is an embedded edge device designed for environmental data acquisition, local telemetry processing, persistent storage, and network visualization in industrial environments.

![System Architecture](images/system_architecture.png)

The firmware executes a periodic polling cycle to read raw sensor registers from an RS485 air quality sensor, performs unit conversion and US EPA AQI calculations on the Cortex-M processor, records time-stamped entries to a microSD card, and serves dynamic web pages over Ethernet.

The main components are:

* Modbus RTU master communication engine
* US EPA AQI computation and breakpoint evaluator
* FatFs microSD persistent CSV datalogging
* lwIP TCP/IP stack and embedded HTTP server
* Server-Side Includes (SSI) dynamic tag substitution
* Diagnostic status indication and error recovery state machine

---

## 2. Sensor Data Acquisition & Modbus Polling

The gateway communicates with the environmental sensor over a half-duplex RS485 bus via UART4 and a MAX3485 transceiver.

The polling sequence runs every 10 seconds (`PERIOD_MS = 10000`):

1. **Environmental Telemetry (FC 04)**: Transmits a Read Input Registers request for 7 consecutive registers starting at address `30008`. The 19-byte response provides temperature, humidity, atmospheric pressure, PM1.0, PM2.5, and PM10.
2. **Timestamp Acquisition (FC 03)**: Transmits a Read Holding Registers request for 2 registers starting at address `40005`. The 9-byte response provides a 32-bit Unix epoch timestamp.
3. **CRC-16 Validation**: Verifies the 16-bit Modbus CRC (`0xA001` polynomial) for each received frame.
4. **Frame Integrity Check**: Verifies slave ID, function code, and byte count before passing payload bytes to the processing pipeline.

If communication times out or CRC validation fails, the gateway flags an error condition and retries on the subsequent polling period.

---

## 3. Edge Analytics & AQI Computation

Raw register values received from the sensor are converted into standard engineering units using scale factors:

* **Temperature**: Multiplied by $0.01\ ^\circ\text{C}$
* **Humidity**: Multiplied by $0.01\ \%$
* **Atmospheric Pressure**: Multiplied by $0.1\ \text{hPa}$
* **Particulate Matter (PM1, PM2.5, PM10)**: Multiplied by $0.1\ \mu\text{g/m}^3$

The US Air Quality Index is calculated using piecewise linear interpolation across official US EPA breakpoint tables for PM2.5 and PM10:

$$I_p = \frac{I_{Hi} - I_{Lo}}{BP_{Hi} - BP_{Lo}} (C_p - BP_{Lo}) + I_{Lo}$$

The system evaluates both pollutants and selects the maximum index:

$$\text{AQI} = \max(\text{AQI}_{\text{PM2.5}}, \text{AQI}_{\text{PM10}})$$

---

## 4. Local Storage & FatFs CSV Logging

The gateway uses the FatFs file system driver over a hardware SPI interface (SPI1) connected to the microSD card socket.

The storage routine handles:

1. **Volume Mount**: Initializes and mounts the FAT32 volume at startup.
2. **File Verification (`f_stat`)**: Checks for the existence of `data.csv`. If absent, creates the file and writes the standard CSV header:
   ```text
   Timestamp,Temperature,Humidity,Pressure,PM1,PM2.5,PM10,AQI
   ```
3. **Record Appending**: Appends new measurements formatted with local timestamps (UTC+3 offset) and measured metrics in CRLF-terminated lines.
4. **Flush & Close**: Synchronizes file data to storage to prevent corruption during unexpected power loss.

---

## 5. Embedded HTTP Server & SSI Templating

The networking subsystem utilizes the lwIP lightweight TCP/IP stack running on an RMII Ethernet interface with a LAN8742A PHY.

Dynamic content delivery is implemented via Server-Side Includes (SSI):

* `httpd_init()` launches the embedded HTTP daemon.
* `http_set_ssi_handler()` registers 8 dynamic tag identifiers: `pm25`, `pm10`, `pm1`, `temp`, `hum`, `press`, `aqi`, `updated`.
* When a browser requests the dashboard, the HTTP server replaces each `<!--#tag-->` comment in `web/air_quality_monitor.html` with real-time formatted values directly in the TCP stream.

This architecture delivers dynamic telemetry without the memory overhead of a heavy scripting engine or full client-side API layer.

---

## 6. Reliability & LED Diagnostics

Dedicated diagnostic LEDs provide immediate hardware-level status feedback:

* **Modbus Status (GPIOA Pin 3)**:
  * `MODBUS_IDLE`: LED OFF
  * `MODBUS_BUSY`: 500 ms toggle during active polling
  * `MODBUS_OK`: 100 ms pulse on valid transaction
  * `MODBUS_ERROR`: Solid ON on timeout, frame corruption, or CRC failure
* **SD Card Status (GPIOC Pin 0)**:
  * `SD_IDLE`: LED OFF
  * `SD_BUSY`: 500 ms toggle during disk operations
  * `SD_OK`: 100 ms pulse on successful file write
  * `SD_ERROR`: Solid ON on mount failure or disk write error

---

## 7. Web Interface & Localization

The gateway serves `web/air_quality_monitor.html`, providing an industrial browser dashboard:

![Air Quality Web Dashboard](images/dashboard.jpg)

* **Bilingual Support**: Instant toggle between English and Arabic with automated RTL/LTR layout adjustment.
* **EPA Color Coding**: Dynamic visual classification according to US EPA AQI levels (Good, Moderate, Unhealthy for Sensitive Groups, Unhealthy, Very Unhealthy, Hazardous).
* **Automatic Refresh**: HTTP meta-refresh directive periodically updates telemetry in synchronization with sensor sampling intervals.

---

## 8. Overall Flow

The overall processing flow is:

**RS485 Modbus Polling → CRC Validation → Unit Conversion → AQI Computation → MicroSD CSV Logging → lwIP SSI Injection → Web Dashboard**

The firmware separates peripheral communication, arithmetic processing, persistent logging, and network presentation into modular stages, ensuring deterministic operation without external cloud dependencies.
