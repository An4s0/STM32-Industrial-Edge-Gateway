# STM32 Industrial Edge Gateway

**An Ethernet-Based Environmental Monitoring System for Industrial Edge Computing**

An embedded industrial edge gateway that acquires environmental measurements from an air quality sensor using **Modbus RTU over RS485**, processes the collected data, calculates the **US Air Quality Index (AQI)**, stores historical measurements locally, and serves a real-time web dashboard over Ethernet.

The system is designed to operate entirely within a local network without requiring cloud services, external APIs, or internet connectivity, making it suitable for industrial automation, environmental monitoring, and edge computing applications.

---

# Features

- Real-time environmental monitoring
- Modbus RTU communication over RS485
- Embedded Ethernet web dashboard
- Dynamic web pages using Server Side Includes (SSI)
- Local data logging with CSV export
- US Air Quality Index (AQI) calculation
- Live browser-based dashboard
- Bilingual user interface (English / Arabic)
- Automatic language switching
- Sensor communication monitoring
- Industrial status indication using LEDs
- Fully offline operation (No cloud or internet required)

---

# System Architecture

```text
                  +----------------------+
                  |   Air Quality Sensor |
                  +----------+-----------+
                             |
                     Modbus RTU (RS485)
                             |
             Industrial Edge Gateway
                             |
        +--------------------+--------------------+
        |                                         |
 Local Data Storage                    Embedded Web Dashboard
        |                                         |
        +--------------------+--------------------+
                             |
                     Ethernet Network
                             |
                    Web Browser Dashboard
```

---

# System Workflow

1. Poll the environmental sensor at regular intervals.
2. Read environmental measurements.
3. Convert raw register values into engineering units.
4. Calculate the US Air Quality Index (AQI).
5. Store measurements as historical records.
6. Update the embedded web dashboard.
7. Serve live data over the local Ethernet network.

---

# Measured Parameters

- Temperature
- Humidity
- Atmospheric Pressure
- PM1
- PM2.5
- PM10
- US Air Quality Index (AQI)

---

# Dashboard Features

- Real-time environmental data
- AQI visualization
- Automatic data refresh
- Local Ethernet access
- Responsive design
- English and Arabic interface
- AQI status indication using EPA color categories

---

# Data Logging

Example CSV record:

```text
Timestamp,Temperature,Humidity,Pressure,PM1,PM2.5,PM10,AQI
2026-06-14 12:00:00,31.20,46.00,1012.0,12.5,18.3,25.7,72
```

---

# Reliability Features

- Communication integrity verification
- Communication timeout detection
- Sensor offline monitoring
- Runtime system status indication
- Automatic recovery support
- Local data storage without internet dependency

---

# Technologies

- Embedded Systems
- Edge Computing
- Industrial IoT (IIoT)
- Industrial Communication
- Modbus RTU
- RS485
- Ethernet
- Embedded Web Technologies
- Data Logging
- Air Quality Monitoring

---

## Project Goals

- Build a reliable industrial edge gateway for environmental monitoring.
- Enable real-time local visualization without cloud dependency.
- Demonstrate industrial communication, embedded networking, and data acquisition.
- Provide a scalable foundation for future industrial edge applications.
