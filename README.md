# Bluetooth Controlled Car (Arduino)

## 📌 Project Overview
The Bluetooth Controlled Car is a wireless robotic vehicle developed using Arduino and Bluetooth communication technology.  
The system enables real-time directional control through a smartphone application, demonstrating practical implementation of embedded systems and motor driver interfacing.

This project focuses on wireless communication, motor control logic, and hardware integration in robotics systems.

---

## 🎯 Objectives
- To design a wireless robotic control system using Bluetooth
- To implement motor driver interfacing using L298N
- To develop structured embedded C logic for real-time control
- To demonstrate practical robotics prototyping

---

## 🛠️ Hardware Components
- Arduino UNO
- HC-05 Bluetooth Module
- L298N Motor Driver Module
- DC Motors with Wheels
- Robotic Chassis
- Rechargeable Battery Pack
- Connecting Wires

---

## ⚙️ System Architecture

Smartphone App  
        ↓  
HC-05 Bluetooth Module  
        ↓  
Arduino UNO (Command Processing)  
        ↓  
L298N Motor Driver  
        ↓  
DC Motors (Movement Control)

---

## 🔄 Working Principle
1. The smartphone sends directional commands via Bluetooth.
2. The HC-05 module receives the data wirelessly.
3. Arduino processes the received command.
4. Based on the command, the L298N motor driver activates specific motors.
5. The vehicle performs directional movement (Forward, Backward, Left, Right, Stop).

---

## 📱 Command Structure

| Command | Action |
|----------|--------|
| F        | Move Forward |
| B        | Move Backward |
| L        | Turn Left |
| R        | Turn Right |
| S        | Stop |

---

## 💡 Technical Concepts Applied
- Embedded C Programming
- Serial Communication
- Bluetooth Protocol Basics
- Motor Driver Interfacing
- PWM (Optional for Speed Control)
- Hardware Testing & Debugging

---

## 🚀 Future Enhancements
- Speed control using PWM
- Obstacle avoidance integration
- Mobile app custom interface
- Camera module integration
- Autonomous mode addition

---

## 📂 Repository Structure
```
bluetooth-controlled-car-arduino/
│
├── code/
│   └── Bluetooth_Controlled_Car.ino
│
├── images/
│   └── project_image.jpg
│
└── README.md
```

---

## 👨‍💻 Author
**Parag Saini**  
Robotics & AI Instructor  
Arduino | Embedded Systems | IoT | STEM Education

---

## 📜 License
This project is licensed under the MIT License.
