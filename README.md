# project-Kaivarta

# 🚢 Integrated Safety & Fishing Advisory System

### An IoT-Based Maritime Safety and Fishing Advisory Solution

## 📌 Project Overview

The **Integrated Safety & Fishing Advisory System** is an IoT-based project designed to improve the safety of small-scale fishermen by providing affordable maritime boundary warnings, emergency communication and fishing-related advisories.

The system uses GPS technology and an ESP32 microcontroller to monitor a boat's geographical location and detect proximity to predefined maritime boundaries. It provides onboard alerts even when internet connectivity is unavailable.

A cellular communication system connects the onboard device to a shore-side monitoring dashboard, enabling fleet tracking, location monitoring and SOS incident management.

The project aims to make maritime safety technology more accessible to small-scale fishing communities.

## 🎯 Objectives

- Prevent accidental maritime boundary crossings.
- Provide real-time onboard safety warnings.
- Enable emergency SOS communication with GPS coordinates.
- Monitor fishing boats through a centralized dashboard.
- Provide weather and Potential Fishing Zone (PFZ) advisories.
- Develop an affordable and scalable maritime safety solution.
- Ensure essential safety functions continue working without internet connectivity.

## 🔌 Hardware Components

- ESP32 Development Board
- NEO-6M GPS Module
- SIM800L GSM Module (bench prototype)
- OLED Display
- RGB LEDs / Status LEDs
- Buzzer
- SOS Push Button
- Power Supply and Battery
- Optional environmental sensors

## 🏗️ System Architecture

The system consists of three major sections:

**1. Onboard Unit**
- GPS module collects location coordinates.
- ESP32 processes GPS information.
- Boundary detection logic identifies the boat's safety status.
- Alerts are generated locally.

**2. Communication Layer**
- Cellular communication transfers location and status information.
- MQTT and HTTP support communication with the backend.
- SOS messages are handled through a separate emergency communication path.

**3. Backend and Dashboard**
- Backend receives and validates incoming information.
- PostgreSQL with PostGIS stores boat locations and tracking information.
- WebSocket provides real-time dashboard updates.
- Dashboard displays fleet locations, safety conditions and SOS incidents.

## ⚙️ Working Principle

1. The GPS module obtains the boat's current latitude and longitude.
2. The ESP32 validates the GPS coordinates.
3. The onboard controller compares the coordinates with the stored maritime boundary.
4. The system determines whether the boat is in a safe, caution or critical zone.
5. Appropriate onboard alerts are generated.
6. When cellular connectivity is available, the boat's location and status are transmitted to the backend.
7. The backend stores and processes the received information.
8. The shore-side dashboard displays boat locations and safety information.
9. When an SOS event occurs, the system captures the latest valid location and initiates emergency communication.

## 🚀 Future Enhancements

- Integration with verified real-time INCOIS and IMD data feeds.
- Testing with actual fishing vessels.
- Improved offshore communication and connectivity.
- Marine-grade hardware enclosure.
- Battery optimization and power management.
- Integration with authorized maritime boundary data.
- Further validation of SOS delivery and emergency response.

## 🌍 Real-World Applications

- Small-scale fishing boats.
- Maritime boundary monitoring.
- Fishing fleet management.
- Emergency location tracking.
- Coastal safety monitoring.
- Maritime advisory systems.







---

**⭐ If you find this project interesting, consider giving this repository a star!**
