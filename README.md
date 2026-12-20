# ResQSense – Smart Survivor Detection System

**Team SYNTRIX | Fusion Hackathon**

## About the Project

ResQSense is an ESP32-based smart survivor detection prototype designed to assist rescue teams during disaster situations, especially building collapses.

The system uses motion and sound sensors to identify areas that may require further inspection. Its purpose is to help rescuers locate possible survivors while reducing the need to immediately enter dangerous or inaccessible areas.

## Problem Statement

During disasters such as building collapses, locating people trapped inside damaged structures is difficult and can put rescue personnel at risk.

ResQSense aims to provide an initial indication of possible human presence using sensor-based detection.

## Proposed Solution

The system combines two sensors:

- **PIR Sensor (HC-SR501):** Detects motion.
- **KY-037 Sound Sensor:** Detects sound.

An ESP32 microcontroller processes the sensor readings using AND logic. When both motion and sound are detected, the system activates the LED alert and displays the alert status on the OLED display.

## Components Used

- ESP32 Development Board
- HC-SR501 PIR Motion Sensor
- KY-037 Sound Sensor
- OLED Display (SSD1306)
- LED Indicator
- Breadboard and Jumper Wires

## Working Principle

1. The PIR sensor monitors motion.
2. The sound sensor monitors sound levels.
3. Both sensor readings are sent to the ESP32.
4. The ESP32 processes the readings using AND logic.
5. When both conditions are satisfied, the LED alert is activated.
6. The OLED displays sensor readings and system status.

## System Logic

**Motion Detected AND Sound Detected → Alert ON**

Otherwise → Alert OFF.

## Repository Structure

```text
ResQSense/
│
├── README.md
│
├── Report/
│   └── ResQSense_Project_Report.docx
│
└── Source_Code/
    └── ResQSense.ino
```

## Applications

- Disaster response operations
- Building collapse situations
- Search and rescue assistance
- Initial inspection of inaccessible areas
- Safety and emergency management

## Limitations

- Sensor readings may be affected by environmental conditions.
- Motion and sound detection alone cannot confirm the presence of a survivor.
- The prototype is intended as an initial indication and must not replace professional rescue assessment or established search methods.

## Future Scope

- Integration of additional sensing technologies.
- Improved detection and signal processing.
- Wireless monitoring and remote alerts.
- Development of a more advanced portable rescue-assistance system.

## Team Details

**Team Name: SYNTRIX**

**Institution:** KPR Institute of Engineering and Technology, Coimbatore

**Team Members:**
- MONIKKA V S
- NEERAJKRISHNA J R
- SHAKTHI SARVESH S
- DHARSHNA S
- HARIDEV M R
- SHANKAR KRISHNA S

**Faculty Mentor:** Dr. G. Sangeetha

## Project Theme

Safety, Security & Disaster Management

---

**ResQSense – Supporting safer and smarter search and rescue operations.**
