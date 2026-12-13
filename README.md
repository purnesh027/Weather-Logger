# Weather Data Logger Using Sensors and Storage Devices

## 1. Project Overview

The Weather Data Logger is an Arduino-based simulation project that collects environmental data using sensors and displays the measured values. It monitors temperature and light intensity and records the readings through the Serial Monitor.

The project is developed and simulated using **Tinkercad Circuits**.

## 2. Objectives

- Measure environmental temperature using a TMP36 sensor.
- Monitor light intensity using an LDR sensor.
- Display sensor readings on a 16×2 LCD.
- Record sensor readings through the Serial Monitor.
- Understand sensor interfacing and data logging using Arduino.

## 3. Components Required

| S.No. | Component | Quantity |
|---|---|---|
| 1 | Arduino UNO R3 | 1 |
| 2 | TMP36 Temperature Sensor | 1 |
| 3 | LDR (Photoresistor) | 1 |
| 4 | 16×2 LCD Display | 1 |
| 5 | 10kΩ Resistor | 1 |
| 6 | 220Ω Resistor | 1 |
| 7 | 10kΩ Potentiometer | 1 |
| 8 | Breadboard | 1 |
| 9 | Jumper Wires | As required |

## 4. Software Requirements

- Tinkercad Circuits
- Arduino IDE (optional)
- C/C++ programming

## 5. Circuit Connections

### TMP36 Temperature Sensor

| TMP36 Pin | Arduino Pin |
|---|---|
| Left (+Vs) | 5V |
| Middle (Vout) | A0 |
| Right (GND) | GND |

### LDR Sensor

| Component | Connection |
|---|---|
| LDR first leg | 5V |
| LDR second leg | A1 |
| 10kΩ resistor first leg | A1 |
| 10kΩ resistor second leg | GND |

### 16×2 LCD Display

| LCD Pin | Arduino Pin |
|---|---|
| RS | D12 |
| E | D11 |
| D4 | D5 |
| D5 | D4 |
| D6 | D3 |
| D7 | D2 |
| RW | GND |
| VSS | GND |
| VDD | 5V |
| V0 | Potentiometer middle pin |
| LED+ | 5V through 220Ω |
| LED− | GND |

## 6. Working Principle

1. The TMP36 sensor measures the surrounding temperature.
2. The LDR detects changes in light intensity.
3. Arduino UNO reads the analog sensor values.
4. The Arduino processes the sensor readings.
5. The LCD displays the temperature and light intensity.
6. The Serial Monitor records the readings every 5 seconds.

## 7. Expected Output

### LCD Display

```text
Temp:28.5 C
Light:650
```

### Serial Monitor

```text
WEATHER DATA LOGGER
------------------------------
Record,Temperature(C),Light
1,28.5,650
2,29.0,720
3,29.5,680
4,30.0,750
```

*Note: Values shown are example readings.*

## 8. Features

- Real-time temperature monitoring.
- Light intensity measurement.
- LCD-based monitoring.
- Automatic data logging at 5-second intervals.
- Serial Monitor output in CSV format.
- Simple and beginner-friendly Arduino implementation.

## 9. Applications

- Environmental monitoring.
- Weather observation systems.
- Smart agriculture.
- Greenhouse monitoring.
- Basic weather data collection.

## 10. Future Enhancements

- Add an SD card module for permanent data storage.
- Integrate a humidity sensor.
- Add an RTC module for date and time recording.
- Implement Wi-Fi connectivity for remote monitoring.
- Develop a web-based weather monitoring dashboard.
- Generate historical weather reports and graphs.

## 11. Conclusion

The Weather Data Logger project demonstrates how Arduino and sensors can be used to monitor environmental parameters. It measures temperature and light intensity and displays the readings on an LCD while recording them through the Serial Monitor. This project provides a foundation for developing advanced weather monitoring and data storage systems.

## 12. Project Information

- **Project Name:** Weather Data Logger Using Sensors and Storage Devices
- **Platform:** Tinkercad Circuits
- **Controller:** Arduino UNO R3
- **Programming Language:** C/C++
- **Project Domain:** Embedded Systems and Sensor Interfacing
