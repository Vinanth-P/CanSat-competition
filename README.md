# 🛰️ CanSat Competition 2025 – My Project 🚀

This is **my personal project** for the **CanSat Design, Build & Launch Competition 2025**, organized by the **Physics Club, SVNIT Surat** as part of **National Space Day 2025**.  

In this repository, you'll find all the **Arduino/ESP32 code** I developed to test individual sensors and run the integrated **CanSat system** for the competition.

---
## 📂 Project Structure

```text
CanSat-Competition-Physics-Club-SVNIT-2025/
├── 1. Starting Guide/              # Setup & installation guides
│   ├── Installing arduino IDE and drivers/
│   └── Adding ESP32 Board/
├── 2. Sensors/                     # Sensor test codes & documentation
│   ├── test/                       # Individual sensor test scripts
│   │   ├── bmp180/
│   │   ├── mpu6050/
│   │   ├── lora-transmitter-sx1278/
│   │   ├── lora-receriver-sx1278/
│   │   └── esp_32_led_blinker/
├── 3. Final/                       # Integrated CanSat code
│   ├── Sensors/
│   │   ├── All_integrated/
│   │   ├── All_integrated_final/
│   │   ├── BMP180/
│   │   ├── MPU6050_6-axis/
│   │   └── transmitter/
│   └── Ground station/
│       └── receiver/
└── README.md


## 🛠️ Getting Started

1. Clone or download this project:
   ```bash
   git clone <your-repo-url>
   ```

2. Follow the **Starting Guide** to install Arduino IDE and ESP32 drivers if you haven't already.  
3. Navigate to `2. Sensors/test/` and upload individual sensor test codes to verify each module.  
4. Once all sensors are working, open the integrated code from `3. Final/Sensors/`.  
5. Upload to your microcontroller (ESP32 or Arduino).  
6. Use **Serial Monitor** or the ground station receiver to view live telemetry.  

---

## 🛰️ CanSat System Overview

My CanSat project includes:
- **Data Collection**: Temperature, pressure, altitude, orientation, and acceleration  
- **Wireless Transmission**: LoRa-based telemetry transmission  
- **Ground Station**: Receiver code for capturing live data  
- **Integrated System**: All sensors working together in the final payload

---

## ✅ Key Features

✅ Multiple sensor integration (BMP180, MPU6050, LoRa modules)  
✅ Real-time telemetry transmission  
✅ Ground station receiver for data monitoring  
✅ Modular test codes for easy debugging  

---

## 📋 Competition Info

This project was developed for the **CanSat Competition 2025** organized by the **Physics Club, SVNIT Surat** as part of **National Space Day 2025**.  

**Competition Details:**
- Prize Pool: ₹10,000+  
- Certificates for all participants  
- Individual & Team Registrations allowed  

---

## 📝 License & Credits

This is my personal implementation for the competition. Code structure and integration methods are based on my research and testing during the competition preparation.  

✨ Special thanks to the **Physics Club Rocketry Team, SVNIT Surat** for organizing this amazing competition!
