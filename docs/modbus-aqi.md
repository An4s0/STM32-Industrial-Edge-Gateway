# Modbus & AQI Specifications

This document summarizes the Modbus RTU communication specifications, US EPA AQI calculation algorithms, data logging schemas, and SSI tags implemented by the STM32 Industrial Edge Gateway.

> **Important:** The gateway functions as an autonomous Modbus RTU master. It polls field instrumentation, validates frame integrity with CRC-16, computes EPA air quality indices, and persists structured CSV records without requiring remote cloud servers.

---

## 1. Modbus RTU Communication

Implemented in `Firmware/STM32_Industrial_Edge_Gateway_F767ZI/Core/Src/main.c`.

### Bus Parameters

* **Baud Rate**: 19200 bps (configurable)
* **Data Bits**: 8
* **Stop Bits**: 1
* **Parity**: None
* **Duplex**: Half-Duplex (RS485 Differential A/B)
* **Slave Address**: `0x01`
* **Polling Interval**: 10 seconds (`PERIOD_MS = 10000`)

### Modbus Transactions

| Function Code | Target Address | Register Count | Request Payload | Response Size | Data Acquired |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `0x04` (Read Input Registers) | `0x0007` (30008) | 7 | `01 04 00 07 00 07 81 CD` | 19 Bytes | Temperature, Humidity, Pressure, PM1, PM2.5, PM10 |
| `0x03` (Read Holding Registers) | `0x0004` (40005) | 2 | `01 03 00 04 00 02 85 CA` | 9 Bytes | 32-bit Unix Epoch Timestamp |

### Register Mapping

| Address | Type | Name | Raw Range | Scaling | Unit | Description |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `30008` | Input Register | Temperature | `-4000 … +8500` | $\times 0.01$ | $^\circ\text{C}$ | Ambient temperature |
| `30009` | Input Register | Relative Humidity | `0 … 10000` | $\times 0.01$ | $\%$ RH | Relative humidity |
| `30010` | Input Register | Reserved / Aux | `0 … 65535` | — | — | Internal diagnostic word |
| `30011` | Input Register | Atmospheric Pressure | `3000 … 11000` | $\times 0.1$ | $\text{hPa}$ | Barometric atmospheric pressure |
| `30012` | Input Register | PM1.0 | `0 … 10000` | $\times 0.1$ | $\mu\text{g/m}^3$ | Particulate matter $\le 1.0\ \mu\text{m}$ |
| `30013` | Input Register | PM2.5 | `0 … 10000` | $\times 0.1$ | $\mu\text{g/m}^3$ | Particulate matter $\le 2.5\ \mu\text{m}$ |
| `30014` | Input Register | PM10 | `0 … 10000` | $\times 0.1$ | $\mu\text{g/m}^3$ | Particulate matter $\le 10\ \mu\text{m}$ |
| `40005`–`40006` | Holding Register | Timestamp | `0 … 2^{32}-1` | $\times 1$ | Seconds | 32-bit Unix epoch timestamp (UTC) |

### CRC-16 Calculation

Modbus frames are verified using standard CRC-16 (polynomial `0xA001`, initial value `0xFFFF`):

```c
uint16_t Modbus_CRC16(uint8_t *buf, uint16_t len)
{
  uint16_t crc = 0xFFFF;
  for (uint16_t i = 0; i < len; i++) {
    crc ^= buf[i];
    for (uint8_t j = 0; j < 8; j++) {
      if (crc & 1)
        crc = (crc >> 1) ^ 0xA001;
      else
        crc >>= 1;
    }
  }
  return crc;
}
```

---

## 2. US EPA AQI Calculation Algorithm

The gateway calculates the US Air Quality Index using piecewise linear interpolation:

$$I_p = \frac{I_{Hi} - I_{Lo}}{BP_{Hi} - BP_{Lo}} (C_p - BP_{Lo}) + I_{Lo}$$

Where:
* $I_p$: The Air Quality Index for pollutant $p$
* $C_p$: The rounded concentration of pollutant $p$
* $BP_{Hi}$: The breakpoint concentration that is $\ge C_p$
* $BP_{Lo}$: The breakpoint concentration that is $\le C_p$
* $I_{Hi}$: The AQI value corresponding to $BP_{Hi}$
* $I_{Lo}$: The AQI value corresponding to $BP_{Lo}$

### PM2.5 Breakpoints

| Concentration Range ($C_{Lo} - C_{Hi}$ in $\mu\text{g/m}^3$) | AQI Range ($I_{Lo} - I_{Hi}$) | Category | Visual Color Code |
| :--- | :--- | :--- | :--- |
| `0.0 - 9.0` | `0 - 50` | Good | Green (`#00e400`) |
| `9.1 - 35.4` | `51 - 100` | Moderate | Yellow (`#ffff00`) |
| `35.5 - 55.4` | `101 - 150` | Unhealthy for Sensitive Groups | Orange (`#ff7e00`) |
| `55.5 - 125.4` | `151 - 200` | Unhealthy | Red (`#ff0000`) |
| `125.5 - 225.4` | `201 - 300` | Very Unhealthy | Purple (`#8f3f97`) |
| `225.5 - 325.4` | `301 - 400` | Hazardous | Maroon (`#7e0023`) |
| `325.5 - 500.4` | `401 - 500` | Hazardous | Maroon (`#7e0023`) |

### PM10 Breakpoints

| Concentration Range ($C_{Lo} - C_{Hi}$ in $\mu\text{g/m}^3$) | AQI Range ($I_{Lo} - I_{Hi}$) | Category | Visual Color Code |
| :--- | :--- | :--- | :--- |
| `0 - 54` | `0 - 50` | Good | Green (`#00e400`) |
| `55 - 154` | `51 - 100` | Moderate | Yellow (`#ffff00`) |
| `155 - 254` | `101 - 150` | Unhealthy for Sensitive Groups | Orange (`#ff7e00`) |
| `255 - 354` | `151 - 200` | Unhealthy | Red (`#ff0000`) |
| `355 - 424` | `201 - 300` | Very Unhealthy | Purple (`#8f3f97`) |
| `425 - 504` | `301 - 400` | Hazardous | Maroon (`#7e0023`) |
| `505 - 604` | `401 - 500` | Hazardous | Maroon (`#7e0023`) |

### Final Index Aggregation

The composite index is determined by the governing pollutant:

$$\text{AQI} = \max(\text{AQI}_{\text{PM2.5}}, \text{AQI}_{\text{PM10}})$$

---

## 3. Data Logging & CSV Record Schema

Telemetry records are appended to `data.csv` on the FAT32 microSD storage after each polling interval (reference sample: `web/example_data.csv`).

### Record Schema

| Column | Name | Type | Unit | Precision | Example |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | `Timestamp` | String | ISO / Local | `YYYY-MM-DD HH:MM:SS` | `2026-07-11 20:55:36` |
| 2 | `Temperature` | Float | $^\circ\text{C}$ | 2 decimal places | `21.08` |
| 3 | `Humidity` | Float | $\%$ RH | 2 decimal places | `30.48` |
| 4 | `Pressure` | Float | $\text{hPa}$ | 1 decimal place | `1015.6` |
| 5 | `PM1` | Float | $\mu\text{g/m}^3$ | 1 decimal place | `26.1` |
| 6 | `PM2.5` | Float | $\mu\text{g/m}^3$ | 1 decimal place | `2.7` |
| 7 | `PM10` | Float | $\mu\text{g/m}^3$ | 1 decimal place | `63.8` |
| 8 | `AQI` | Unsigned Integer | Index (0–500) | Integer | `55` |

### Sample Output

```text
Timestamp,Temperature,Humidity,Pressure,PM1,PM2.5,PM10,AQI
2026-07-11 20:55:36,21.08,30.48,1015.6,26.1,2.7,63.8,55
2026-07-11 20:55:46,21.09,30.50,1015.6,26.2,2.8,63.7,55
```

---

## 4. Server-Side Includes (SSI) Tag Specification

The lwIP HTTP server dynamically substitutes HTML comment tags in `web/air_quality_monitor.html` with real-time values:

| SSI Tag | Source Variable | Output Format | Description |
| :--- | :--- | :--- | :--- |
| `<!--#pm25-->` | `data.pm25` | `%.1f` | PM2.5 concentration ($\mu\text{g/m}^3$) |
| `<!--#pm10-->` | `data.pm10` | `%.1f` | PM10 concentration ($\mu\text{g/m}^3$) |
| `<!--#pm1-->` | `data.pm1` | `%.1f` | PM1.0 concentration ($\mu\text{g/m}^3$) |
| `<!--#temp-->` | `data.temperature` | `%.2f` | Ambient temperature ($^\circ\text{C}$) |
| `<!--#hum-->` | `data.humidity` | `%.2f` | Relative humidity ($\%$) |
| `<!--#press-->` | `data.pressure` | `%.1f` | Atmospheric pressure ($\text{hPa}$) |
| `<!--#aqi-->` | `data.aqi` | `%u` | Calculated composite AQI (0–500) |
| `<!--#updated-->` | `HAL_GetTick() - lastSampleTick` | `%lu` | Seconds elapsed since last valid sample |
