# 🌱 Smart Agricultural Rover

### An IoT-Based Dual-Mode Agricultural Seeding Rover for Precision Planting and Soil Moisture Monitoring

The **Smart Agricultural Rover** is an ESP32-based agricultural automation prototype designed to support small-to-medium-scale farming operations. It integrates four-wheel mobility, Bluetooth-based wireless control, real-time soil moisture monitoring, hydro-seeding and gravity-fed dry-seed dispensing into a single mobile platform.

The system uses an ESP32 microcontroller as its central processing unit to coordinate the motors, soil moisture sensor, water pump and servo-operated seed dispensing mechanism.

---

## 📸 Project Prototype

The following images showcase our actual hardware implementation.

### Front View
![Smart Agricultural Rover - Front View](images/prototype-front.jpeg)

### Top View
![Smart Agricultural Rover - Top View](images/prototype-top.jpeg)

### Side View
![Smart Agricultural Rover - Side View](images/prototype-side.jpeg)

---

## 🎯 Project Objectives

- Develop a low-cost agricultural rover using the ESP32 microcontroller.
- Enable wireless movement control through Bluetooth communication.
- Monitor soil moisture conditions using an analog sensor.
- Implement controlled water delivery through a relay-operated pump.
- Develop a gravity-fed dry-seed dispensing mechanism using a servo motor.
- Integrate multiple agricultural operations into a single mobile platform.

---

## ⚙️ Key Features

| Feature | Description |
|---|---|
| Four-Wheel Mobility | Movement using four DC BO gear motors |
| Bluetooth Control | Wireless control through an Android application |
| Soil Moisture Monitoring | Analog soil moisture measurement |
| Hydro-Seeding | Water delivery using a relay-controlled 12V pump |
| Dry-Seed Dispensing | Gravity-fed seed release using an MG996R servo |
| Independent Control | Separate motor and pump state management |
| Real-Time Monitoring | Periodic moisture readings through Serial and Bluetooth |

---

## 🧰 Hardware Components

| Component | Function |
|---|---|
| ESP32 DevKit V1 | Main microcontroller |
| L298N Motor Driver | Controls four DC motors |
| 4 × DC BO Gear Motors | Four-wheel movement |
| Analog Soil Moisture Sensor | Soil moisture measurement |
| MG996R Servo Motor | Controls the seed dispensing gate |
| 12V Mini Water Pump | Water delivery for hydro-seeding |
| 5V Relay Module | Pump switching |
| LM2596 Buck Converter | Converts 12V to regulated 5V |
| 12V Li-Po Battery | Main power supply |
| Cardboard Chassis | Mechanical rover platform |
| Plastic Funnel and Flap | Seed storage and dispensing mechanism |

---

## 💻 Technologies Used

- **Microcontroller:** ESP32 DevKit V1
- **Programming:** Embedded C/C++ (Arduino Framework)
- **Communication:** Bluetooth Serial
- **Motor Control:** L298N Dual H-Bridge
- **Sensor Interface:** Analog-to-Digital Converter (ADC)
- **Actuator Control:** PWM and Relay Switching
- **Power Management:** LM2596 DC-DC Buck Converter

---

## 🏗️ System Architecture

The system is divided into four major functional blocks:

1. **User Input and Sensing:** Android Bluetooth controller and analog soil moisture sensor.
2. **Control and Power Management:** ESP32 microcontroller and LM2596 voltage regulator.
3. **Actuators:** L298N motor driver, MG996R servo and relay-controlled water pump.
4. **Mechanical System:** Four-wheel chassis, seed hopper, dispensing gate and water delivery assembly.

The ESP32 receives Bluetooth commands, processes sensor readings and independently controls the connected actuators.

---

## 🔌 ESP32 GPIO Pin Configuration

| ESP32 GPIO | Connected Component | Function |
|---|---|---|
| GPIO 14 | L298N ENA | Left motor speed control |
| GPIO 27 | L298N IN1 | Motor direction |
| GPIO 26 | L298N IN2 | Motor direction |
| GPIO 32 | L298N ENB | Right motor speed control |
| GPIO 25 | L298N IN3 | Motor direction |
| GPIO 33 | L298N IN4 | Motor direction |
| GPIO 4 | Relay Module | Water pump ON/OFF |
| GPIO 13 | MG996R Servo | Seed gate control |
| GPIO 34 | Soil Moisture Sensor | Analog moisture readings |

The soil moisture sensor is supplied with 3.3V, and its analog output is connected to GPIO 34, an input-only ADC1 channel with 12-bit resolution (0–4095).

---

## 📱 Bluetooth Control Commands

The rover communicates with an Android Bluetooth Serial Controller application using the device name **ESP32_Rover**.

| Command | Operation |
|---|---|
| `F` | Move Forward |
| `B` | Move Backward |
| `S` | Stop Wheels |
| `P` | Turn Water Pump ON |
| `X` | Turn Water Pump OFF |
| `D` | Activate Dry-Seed Dispensing |

The servo-operated seed gate moves from 0° to 90°, remains open for approximately 1000 milliseconds and then returns to 0°.

The Stop command affects wheel movement without changing the existing pump state.

---

## 🔄 Working Methodology

### 1. Rover Movement

The ESP32 receives movement commands through Bluetooth and controls the L298N motor driver. The driver operates the four DC gear motors to move the rover forward, backward or stop.

### 2. Soil Moisture Monitoring

The analog soil moisture sensor measures the soil condition and sends an analog voltage to GPIO 34. The ESP32 processes the signal using its 12-bit ADC and periodically transmits the readings through USB Serial and Bluetooth.

### 3. Hydro-Seeding

The 12V mini water pump is controlled through a relay module. The operator can independently switch the pump ON or OFF using Bluetooth commands.

### 4. Dry-Seed Dispensing

A plastic funnel stores the seeds above a sliding gate. The MG996R servo opens the gate when the `D` command is received, allowing seeds to fall through gravity. The gate closes automatically after approximately one second.

### 5. Power Management

A 12V Li-Po battery supplies the system. The LM2596 buck converter provides a regulated 5V supply for the ESP32 and other sensitive control components. All modules share a common ground reference.

---

## 📊 Soil Moisture Monitoring

The ESP32 samples analog moisture readings approximately every 2000 milliseconds using `millis()`-based timekeeping.

The approximate ADC ranges documented in the project are:

| Soil Condition | ADC Range |
|---|---|
| Dry Soil | 3200–4095 |
| Moist Soil | 1500–3199 |
| Wet / Saturated Soil | 0–1499 |

These values require site-specific calibration because sensor readings vary with soil composition and environmental conditions.

---

## 🧪 Results and Functional Testing

The prototype was tested to verify its major hardware and firmware functions.

According to the project report, all 10 documented functional test cases passed.

| Test | Expected Function | Result |
|---|---|---|
| Forward Movement | All wheels move forward | PASS |
| Reverse Movement | All wheels move backward | PASS |
| Wheel Stop | Wheels stop independently | PASS |
| Pump ON | Water pump activates | PASS |
| Pump OFF | Water pump stops | PASS |
| Dry-Seed Dispensing | Servo releases seeds | PASS |
| Soil Moisture Reading | ADC readings are transmitted | PASS |
| Movement + Watering | Both operate together | PASS |
| Independent Pump Control | Pump state is preserved after stop | PASS |
| Bluetooth Reconnection | Device reconnects successfully | PASS |

The tests demonstrate independent subsystem operation, periodic moisture monitoring and Bluetooth-based control.

---

## 📟 Monitoring and Dashboard

The current prototype uses the Arduino IDE Serial Monitor as its primary monitoring dashboard.

It displays periodic soil moisture ADC readings at 115200 baud, while corresponding telemetry is also transmitted through Bluetooth to the Android controller application.

A dedicated cloud-based dashboard has not yet been implemented.

---

## 🚀 Future Scope

The following improvements are planned for future development:

- **Cloud Integration:** ThingSpeak integration for remote monitoring and historical moisture data.
- **Machine Learning:** k-Nearest Neighbour and Decision Tree models for soil moisture classification.
- **GPS Navigation:** Autonomous movement along predefined agricultural paths.
- **Chatbot Integration:** Natural-language interaction using Dialogflow or Gemini API.
- **Solar Power:** Solar charging for extended field operation.
- **Improved Chassis:** Weather-resistant polycarbonate or aluminium construction.

---

## 🌾 Potential Applications

- Precision seeding in small agricultural plots.
- Controlled water delivery in farming environments.
- Soil condition monitoring.
- Agricultural automation demonstrations.
- Educational and research applications involving IoT and embedded systems.

---

## 📁 Repository Structure

```text
ESP32-Smart-Agricultural-Rover/
│
├── README.md
│
├── images/
│   ├── prototype-front.webp
│   ├── prototype-top.webp
│   └── prototype-side.webp
│
├── documentation/
│   ├── README.md
│   └── Project_Report.pdf
│
├── src/
│   └── README.md
│
└── demo/
    └── README.md
```

---

## 📄 Project Documentation

The complete academic project report includes the literature survey, system architecture, circuit diagram, component descriptions, implementation methodology, functional testing, results, comparison with previous research and future scope.

The report will be available in the `documentation` folder.

## 🎥 Project Demonstration

The working demonstration video will be available in the `demo` folder.

---



---

*An academic engineering project exploring the integration of embedded systems, wireless communication and agricultural automation.*
