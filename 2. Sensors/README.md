# 🛰️ My CanSat Sensors & Testing 🚀

This folder contains all the **sensor test codes** and reference materials for my **CanSat Competition 2025** project.  
Here I've documented the **Arduino/ESP32 code** for testing individual sensors and keeping track of their integration progress.

---

## 📂 Folder Structure

```
2. Sensors/
├── test/                              # Individual sensor test scripts
│   ├── bmp180/                        # Pressure & temperature sensor
│   │   └── code_bmp180/
│   │       └── code_bmp180.ino
│   ├── mpu6050/                       # 6-axis accelerometer/gyroscope
│   │   └── code_mpu6050/
│   │       └── code_mpu6050.ino
│   ├── lora-transmitter-sx1278/       # LoRa transmission test
│   │   └── code_lora_transmitter/
│   │       └── code_lora_transmitter.ino
│   ├── lora-receriver-sx1278/         # LoRa receiver test
│   │   └── code_lora_receiver/
│   │       └── code_lora_receiver.ino
│   ├── esp_32_led_blinker/            # ESP32 board test
│   │   └── code_esp_led/
│   │       └── code_esp_led.ino
│   └── bmp_mpu_merged/                # Combined BMP180 + MPU6050
│       └── code_merged/
│           └── code_merged.ino
└── README.md
```

---

## 🛠️ Testing Individual Sensors

Each sensor has its own dedicated test code:

1. **BMP180** – Tests pressure, temperature, and altitude readings
2. **MPU6050** – Tests acceleration and gyroscope data  
3. **LoRa Transmitter** – Sends wireless packets over LoRa  
4. **LoRa Receiver** – Receives and displays LoRa packets  
5. **ESP32 LED Blinker** – Verifies ESP32 board functionality  
6. **Merged Test** – BMP180 and MPU6050 working together  

### Quick Start

1. Open any sensor test code in Arduino IDE
2. Select **Board: ESP32 Dev Module** and correct **COM port**  
3. Upload and open **Serial Monitor** (baud: 115200)  
4. Verify sensor readings in the output  

---

## � Notes for My CanSat Project

These tests form the foundation for my integrated CanSat system. All sensors have been validated and are incorporated into the final payload code.
