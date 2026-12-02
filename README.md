# 🔧 Internet of Things (IoT) - Lab Based Projects

> **Build. Break. Learn. Repeat.** 🔧⚡  
> A practical journey into IoT & Embedded Systems Engineering.

---

## 📖 Overview

> **Supersession notice:** The legacy wording in the next line and the key-features list is retained for historical continuity only. The project-status note below defines the current scope: documented entries, not proof that every project is complete or independently tested.

**IoT LAB** is a curated collection of **22+ real-world IoT and Embedded Systems projects** built using **Arduino Uno, ESP32, and ESP8266**.

This repository focuses on hands-on learning through practical implementations in:

- 🏠 Home Automation & Smart Devices
- 🩺 Health Monitoring & Biomedical Systems
- 🌱 Smart Agriculture & Plant Care
- 📡 Robotics, Radar & Automation Systems
- 🔋 Battery Health & Power Monitoring
- 🧠 Sensor-Based Intelligent Systems
- 📡 Wi-Fi & Communication Systems

The goal is to bridge the gap between **hardware and software integration** using structured, real-time applications.

**Project-status note:** this repository is an index of prototypes, demonstrations, coursework and learning exercises. Completion and hardware-validation status vary by project; the README does not claim that every entry has been independently tested or deployed. Check the selected folder, sketch comments and any project-specific notes before reproducing a build.

**RF safety note:** the `Jammer Project` entry is retained as an educational documentation item only. Do not construct, transmit with or operate signal-jamming equipment without explicit legal authorisation; follow the applicable spectrum rules.

---

# 💻 Project Repository Details

## 🔹 ESP32-Based Projects

| S.No | Project Name | Description | Technologies Used |
|------|--------------|------------|-------------------|
| 1 | ESP32 - Staff Project (Switching On/Off) | IoT-based device control system to remotely switch electrical appliances ON or OFF using ESP32. | ESP32, Embedded C++, IoT |
| 2 | ESP32 - Voice Command | Voice-controlled automation system using ESP32 for smart device control. | ESP32, Embedded C++, Voice Integration |
| 3 | ESP32 - 2 LEDs | Basic ESP32 project demonstrating LED control and GPIO handling. | ESP32, Embedded C++ |
| 4 | ESP32 Attendance System | RFID-based smart attendance system using ESP32 for automated student/staff tracking. | ESP32, RFID, Embedded Systems |
| 5 | ESP32 - Battery Health | Real-time battery health monitoring system using ESP32 to track voltage, current, and charge levels. | ESP32, Sensors, Embedded C++ |
| 6 | ESP32 - Smart Health Monitor | Comprehensive health monitoring system using ESP32 to track vital parameters and display real-time data. | ESP32, Sensors, IoT, Embedded C++ |
| 7 | Plant Watering System (ESP32) | Smart irrigation system that automatically waters plants based on soil moisture levels. | ESP32, IoT, Soil Moisture Sensor |
| 8 | Wi-Fi Extension Using ESP8266 | Wi-Fi range extension and repeater system built using ESP8266 module. | ESP8266, Wi-Fi, Embedded C++ |

---

## 🔹 Arduino-Based Projects

| S.No | Project Name | Description | Technologies Used |
|------|--------------|------------|-------------------|
| 9 | RADAR with Arduino | Ultrasonic sensor-based RADAR system for object detection and distance measurement with visual display. | Arduino, Ultrasonic Sensor, Servo Motor, Processing |
| 10 | 4x4x4 LED Cube | 3D LED cube display project creating stunning visual patterns and animations using 64 LEDs. | Arduino, LED Matrix, Embedded C++ |
| 11 | Health Monitoring System (Arduino) | Real-time health monitoring system measuring vital parameters like heart rate, temperature using Arduino. | Arduino, Sensors, Embedded C++ |
| 12 | Motor Project | DC Motor control project demonstrating speed and direction control using motor drivers. | Arduino, Motor Driver, PWM |
| 13 | Transmission Line Project | Monitoring and fault detection system for transmission lines using Arduino-based sensors. | Arduino, Current/Voltage Sensors, Embedded C++ |

---

## 🔹 Robotics Projects

| S.No | Project Name | Description | Technologies Used |
|------|--------------|------------|-------------------|
| 14 | Vector1 - Waste Robot | Autonomous waste collection robot designed for smart waste management and environmental cleaning. | Arduino, Motors, Sensors, Embedded C++ |
| 15 | Human Following Robot | Robot that detects and follows humans using ultrasonic/IR sensors for autonomous movement. | Arduino, IR/Ultrasonic Sensors, Motor Driver |
| 16 | Robotic Code for Arduino Uno | General-purpose robotic control code for Arduino Uno-based robot platforms. | Arduino Uno, Embedded C++, Motor Control |

---

## 🔹 IoT, Automation & Smart Systems

| S.No | Project Name | Description | Technologies Used |
|------|--------------|------------|-------------------|
| 17 | Smart Home Devices | Web-based smart home control system integrated with microcontrollers for appliance automation. | Arduino/ESP32, HTML, CSS, JavaScript, IoT |
| 18 | Smart Kitchen System | IoT-enabled smart kitchen system for automated appliance control and monitoring. | Arduino/ESP32, Sensors, IoT |
| 19 | Auto Door Open | Automatic door opening system using PIR/IR sensors for contactless entry. | Arduino, PIR Sensor, Servo Motor |
| 20 | Server Project | Server-based IoT project for data logging and remote device management. | ESP32/Arduino, Server, IoT |

---

## 🔹 Biomedical & Specialized Projects

| S.No | Project Name | Description | Technologies Used |
|------|--------------|------------|-------------------|
| 21 | Bio Medical Product | Biomedical device project for patient monitoring and health parameter measurement. | Arduino/ESP32, Biomedical Sensors, Embedded C++ |
| 22 | Jammer Project | Signal jammer project (educational purpose) demonstrating RF signal interruption concepts. | Arduino, RF Module, Embedded C++ |

---

# 🚀 Key Features

> **Legacy wording note:** The following historical feature claim is retained for continuity only; use the project-status note above for the current validation scope.

- ✅ 22+ Real-world IoT & Embedded System applications
- ✅ Arduino Uno, ESP32 & ESP8266 based implementations
- ✅ Sensor interfacing & actuator control
- ✅ RFID, Ultrasonic, IR, PIR, Biomedical sensor integration
- ✅ Robotics & autonomous systems development
- ✅ Structured, modular, beginner-friendly code
- ✅ Practical electronics & automation concepts
- ✅ Web integration for smart home applications
- ✅ Ready for IoT expansion (Cloud, Web, Mobile)

---

# 🛠️ Technologies & Tools

### 🔹 Hardware Platforms
- Arduino Uno
- ESP32
- ESP8266

### 🔹 Programming
- Embedded C / C++
- Arduino Framework
- HTML, CSS, JavaScript (Web Interface)

### 🔹 Sensors & Modules
- Ultrasonic Sensor (HC-SR04)
- PIR / IR Sensors
- RFID Module (RC522)
- Soil Moisture Sensor
- Biomedical Sensors (Heart Rate, Temperature)
- Current & Voltage Sensors
- Servo & DC Motors
- LED Matrices & Cubes
- RF Modules

### 🔹 Development Tools
- Arduino IDE
- Serial Monitor
- Processing (for Radar display)
- GitHub Actions (`.github/workflows/msbuild.yml`) for repository-structure checks only; this workflow does not compile or test firmware.

### 🔹 Web Integration (Smart Home Project)
- HTML
- CSS
- JavaScript

---

# 📂 Repository Structure

```
IoT-LAB/
│
├── 4x4x4-LED-Cube/
├── Auto - Door - Open/
├── Bio Medical Product/
├── ESP32 - Staff Project/
│   └── ESP32_-_Switching_On_Or_Off/
├── ESP32- BATTERY HEALTH/
├── ESP32_-_SMART_HEALTH_MON/
├── ESP8266 GAS/
├── ESP32_-_VOICE_COMMAND/
├── ESP32_2LEDS/
├── ESP32_Attendance/
├── Health monitoring system using arduino/
├── Jammer Project/
├── Motor Project/
├── Plant-Watering-System---ESP32/
├── RADAR with Arduino/
├── Robot/
├── Server/
├── Smart Home Devices/
├── Smart kitchen system/
├── Transmission Line Project !/
├── Wifi Extension Using ESP8266/
├── human_following_robot.ino
├── Robotic_Code_For_ArduinoUno.ino
├── .github/
│   └── workflows/
│       └── msbuild.yml
├── LICENSE
└── README.md
```

---

# ▶️ How to Run the Projects

## 1️⃣ Clone the Repository

```bash
git clone https://github.com/lshariprasad/IoT-LAB.git
```

## 2️⃣ Open Arduino IDE

1. Connect your Arduino Uno / ESP32 / ESP8266
2. Open the desired project folder
3. Select correct Board (`Tools` → `Board`)
4. Select correct Port (`Tools` → `Port`)
5. Click **Upload**

## 3️⃣ Monitor Output

6. Open **Serial Monitor** (`Tools` → `Serial Monitor`)
7. Set the baud rate specified by the selected sketch (for example, `9600` or `115200`)
8. Observe LEDs, sensors, motors, or the web interface, depending on the project

**Project-specific setup:** This repository contains independent sketches, not one universal firmware build. Board packages, pin assignments, external libraries, wiring, and serial settings vary by project. Check the selected folder's README and the sketch before connecting or powering hardware. The repository-level GitHub Actions check validates paths and the presence of Arduino sketches; it does not compile them.

**Credential safety:** Do not commit real Wi-Fi passwords, API keys, or other secrets. Keep local credentials in an ignored configuration file and provide a placeholder example for collaborators. If a real credential has already been committed, rotate it; removing it from the latest file does not erase it from Git history.

---

# 🎯 Learning Objectives

1. Understand IoT fundamentals and architecture
2. Master sensor interfacing techniques
3. Learn hardware–software integration
4. Develop real-time embedded applications
5. Build scalable IoT systems
6. Explore robotics and autonomous systems
7. Implement biomedical and health monitoring solutions
8. Design smart automation for homes and industries

---

# 🔮 Future Enhancements

1. 📷 Add circuit diagrams for each project (inside each folder)
2. 🎥 Include demo videos / GIF previews
3. ☁️ Cloud integration (Firebase / MQTT / AWS IoT)
4. 📊 Web dashboards for real-time monitoring
5. 📦 Modular project documentation with step-by-step guides
6. 🧠 AI-based smart automation features
7. 📱 Mobile app integration for remote control
8. 🔗 Inter-device communication (ESP-NOW / LoRa)

---

# 📊 Repository Stats

| Metric | Value |
|--------|-------|
| Total Projects | 22+ |
| Hardware Platforms | 3 (Arduino, ESP32, ESP8266) |
| Project Categories | 6 |
| License | MIT |

---

## 👨‍💻 Author

**Name:** lshariprasad

**Domain:** IoT & Embedded Systems Engineering

**Focus:** Real-World Hardware Projects & Automation Systems

**GitHub:** [@lshariprasad](https://github.com/lshariprasad)

---

## 📜 License

This project is licensed under the **MIT License**.

You are free to use, modify, and distribute this repository.

See the [LICENSE](LICENSE) file for more details.

---

> ⭐ If you found this repository helpful, please consider giving it a **star**!  
> 💬 Feel free to open issues or contribute to the projects.

---

*Built with ❤️ for the IoT & Embedded Systems community*
