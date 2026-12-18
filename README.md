# ESP32-S3 Edge AI Smart Door Lock

![Platform](https://img.shields.io/badge/MCU-ESP32--S3%20N16R8%20CAM-blue)
![Framework](https://img.shields.io/badge/Framework-Arduino%20ESP32-00979D)
![Edge AI](https://img.shields.io/badge/Edge%20AI-Face%20Detection%20%26%20Recognition-orange)
![Alerts](https://img.shields.io/badge/Alerts-Telegram%20Bot%20API-26A5E4)
![License](https://img.shields.io/badge/License-MIT-green)

An on-device **Edge AI Smart Door Lock** built on the **ESP32-S3 WROOM N16R8 CAM (OV3660)** without external cloud inference dependencies. The system performs real-time **face detection and recognition** directly on the microcontroller, integrates a **4x4 keypad** fallback and **1.3" SH1106G OLED** status interface, triggers **Telegram photo alerts** when an unknown face is detected, and transitions into **ESP32 Light Sleep** with GPIO wake-up to conserve power.

---

## System Architecture

```mermaid
flowchart LR
    CAM["OV3660 Camera"] --> AI["On-Device AI<br/>MSR01 + MNP01 + FaceRec"]
    KP["4x4 Matrix Keypad"] --> FSM["ESP32-S3 State Machine"]
    AI --> FSM
    MC38["MC-38 Door Sensor"] --> FSM
    BTN["Exit Push Button"] --> FSM

    FSM --> OLED["1.3-inch SH1106G OLED"]
    FSM --> RELAY["2N2222 Driver → Solenoid"]
    FSM --> BUZ["Audio Buzzer"]
    FSM -->|"MJPEG Stream :80"| WEB["Local Web Client"]
    FSM -->|"Unknown Face UXGA Photo"| TG["Telegram Bot API"]
```

---

## Key Features

- **On-Device Face Detection & Recognition**: Uses `HumanFaceDetectMSR01`, `HumanFaceDetectMNP01`, and `FaceRecognition112V1S8` backed by a custom SPIFFS flash partition (`fr`, 2 MB) for persistent face embedding storage.
- **On-Device Admin Face Enrollment**: Press `A` on the keypad and enter the admin PIN to enroll new authorized faces without reflashing firmware.
- **Multi-Modal Access & Safety**:
  - Authorized face recognition (`240x240` inference stream).
  - Keypad fallback PIN (`*` submit, `#` cancel).
  - Indoor exit push button (`EXIT_BTN_PIN`).
  - **Anti-collision auto-lock**: Uses the **MC-38** magnetic reed switch to keep the 5-second lock timer paused while the door is physically open.
- **Intruder Detection & Telegram Alert**: Captures a high-resolution **UXGA** frame when an unrecognized face appears and streams it via multipart HTTPS POST (`1024`-byte chunks) to Telegram.
- **Low-Power Light Sleep**: Turns off OLED, Wi-Fi, and camera after 30 seconds of inactivity, waking immediately via GPIO interrupts on keypad rows or the exit button.
- **Live MJPEG HTTP Stream**: Serves real-time video over port `80` on the local network.

---

## Hardware & Pinout

![Hardware Schematic](hardware/schematic.png)

### Peripheral Connections (ESP32-S3 WROOM N16R8 CAM)

| Component | Signal / Role | ESP32-S3 GPIO |
| :--- | :--- | :--- |
| **OLED 1.3" (SH1106G, `0x3C`)** | `SDA` / `SCL` | `GPIO 39` / `GPIO 40` |
| **Solenoid Relay (via 2N2222)** | `RELAY_PIN` | `GPIO 48` |
| **Buzzer (Audio Feedback)** | `BUZZER_PIN` | `GPIO 14` |
| **MC-38 Magnetic Door Sensor** | `MC38_PIN` (`INPUT_PULLUP`) | `GPIO 38` |
| **Indoor Exit Button** | `EXIT_BTN_PIN` (`INPUT_PULLUP`) | `GPIO 46` |
| **4x4 Keypad (Rows 1–4)** | `R1, R2, R3, R4` | `GPIO 1, 2, 42, 41` |
| **4x4 Keypad (Cols 1–4)** | `C1, C2, C3, C4` | `GPIO 47, 21, 20, 19` |
| **OV3660 Camera** | `XCLK`, `SIOD`, `SIOC` | `GPIO 15`, `GPIO 4`, `GPIO 5` |
| **OV3660 Camera** | `VSYNC`, `HREF`, `PCLK` | `GPIO 6`, `GPIO 7`, `GPIO 13` |
| **OV3660 Camera** | `D0–D7` (`Y2–Y9`) | `GPIO 11, 9, 8, 10, 12, 18, 17, 16` |

EasyEDA design files are available in [`hardware/easyeda/`](hardware/easyeda/).

---

## Repository Structure

```text
esp32s3-ai-smart-door-lock/
├── firmware/
│   └── smart_door_lock/
│       ├── smart_door_lock.ino   # Main ESP32-S3 firmware & state machine
│       ├── partitions.csv        # Custom 8MB+ flash table with 2MB `fr` partition
│       └── secrets.h.example     # Template for Wi-Fi, Telegram Bot, and PINs
├── hardware/
│   ├── schematic.png             # Complete wiring schematic
│   └── easyeda/
│       ├── schematic.json        # EasyEDA schematic export
│       └── pcb.json              # EasyEDA PCB layout export
├── LICENSE
└── README.md
```

---

## Getting Started

1. **Configure Credentials**
   ```bash
   cp firmware/smart_door_lock/secrets.h.example firmware/smart_door_lock/secrets.h
   ```
   Edit `secrets.h` with your Wi-Fi SSID/password, Telegram Bot Token, Chat ID, and custom PINs.

2. **Install Dependencies (Arduino IDE 2.x)**
   - Board package: `esp32` by Espressif Systems (tested with `3.0.x` on **ESP32S3 Dev Module** with OPI PSRAM enabled and custom `partitions.csv`).
   - Libraries: `Keypad`, `Adafruit GFX Library`, `Adafruit SH110X`.

3. **Flash Firmware**
   Open `firmware/smart_door_lock/smart_door_lock.ino`, confirm PSRAM is **OPI PSRAM**, ensure `partitions.csv` is in the sketch folder, and upload to the ESP32-S3.

---

## License

Licensed under the [MIT License](LICENSE).
