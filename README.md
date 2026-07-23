# ☀️ Single Axis Solar Tracker using Arduino

## 📘 Project Overview
This project implements a **Single Axis Solar Tracking System** using an Arduino UNO, Light Dependent Resistors (LDRs), and a Servo Motor. The system automatically rotates the solar panel along a single axis to maximize sunlight exposure throughout the day, improving the efficiency of solar energy collection.

## ✨ Features
- Automatically tracks the direction of maximum sunlight.
- Uses multiple LDR sensors to compare light intensity.
- Rotates the solar panel using a servo motor.
- Simple, low-cost, and energy-efficient design.
- Suitable for educational and renewable energy applications.

## 🔧 Components Used
- Arduino UNO
- Servo Motor (SG90)
- 3 × LDR (Light Dependent Resistor)
- 3 × 10kΩ Resistors
- Breadboard
- Jumper Wires
- USB Power Supply

## ⚙️ Working Principle
1. The LDR sensors continuously measure the intensity of sunlight.
2. The Arduino compares the readings from the LDRs.
3. If the light intensity is higher on one side, the Arduino commands the servo motor to rotate the solar panel toward that direction.
4. The panel keeps adjusting until the light received by the sensors is balanced, ensuring maximum exposure to sunlight.

## 🔌 Circuit Diagram

The circuit consists of:
- Three LDRs connected to the analog input pins of the Arduino.
- Each LDR forms a voltage divider using a 10kΩ resistor.
- A Servo Motor connected to a PWM pin for panel movement.
- Power supplied through the Arduino's 5V and GND pins.

![Circuit Diagram](images/circuit_diagram.png)

## 📌 Pin Connections

| Component | Arduino Pin |
|-----------|------------|
| LDR 1 | A0 |
| LDR 2 | A1 |
| LDR 3 | A2 |
| Servo Signal | D9 |
| Servo VCC | 5V |
| Servo GND | GND |

> Update the pin numbers if your code uses different connections.

## 📂 Project Structure

```
Single-Axis-Solar-Tracker/
│
├── Arduino_Code/
│   └── Solar_Tracker.ino
│
├── images/
│   └── circuit_diagram.png
│
├── README.md
└── LICENSE
```

## 🚀 Installation
1. Clone this repository.
2. Open `Solar_Tracker.ino` using the Arduino IDE.
3. Assemble the circuit according to the circuit diagram.
4. Select **Arduino UNO** and the correct COM port.
5. Upload the code.
6. Observe the servo motor automatically adjusting its position according to the light intensity.

## 📊 Results
- Successfully tracks the brightest light source.
- Smooth servo motor movement.
- Improves solar panel alignment with sunlight.
- Demonstrates the basic concept of solar tracking systems.

## 🎯 Applications
- Solar photovoltaic systems
- Renewable energy projects
- Educational demonstrations
- Smart solar charging systems
- Engineering laboratory experiments

## 📈 Future Improvements
- Dual-axis solar tracking.
- Real-time power monitoring.
- IoT-based monitoring using ESP32/ESP8266.
- Automatic data logging.
- Battery charging and energy management.

## 🛠️ Tools & Technologies
- Arduino IDE
- Embedded C / Arduino Programming
- Tinkercad (Simulation)
- Basic Electronics

## 👩‍💻 Author
**Rujula Nagabhyru**

B.Tech – Electrical and Electronics Engineering

National Institute of Technology Warangal

## 📄 License
This project is licensed under the MIT License.# Single-Axis-Solar-Tracker
An Arduino-based prototype of a single-axis solar tracking system using LDR sensors and a servo motor to simulate automatic solar panel orientation toward maximum light intensity.
