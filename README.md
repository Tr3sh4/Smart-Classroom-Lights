# 💡 Smart Classroom Lights: IoT Lighting System

**Smart Classroom Lights** is an IoT system that lets users **turn classroom lights on and off using a mobile app**. The Flutter app sends commands to an **ESP32 microcontroller** over Wi-Fi, and the ESP32 controls the light bulbs wired on a breadboard.

This project was made at the **Technological Institute of the Philippines – Quezon City**, S.Y. 2025–2026.

---

## ✨ Features

- **Remote light control** – turn each classroom light on or off from the app
- **Real-time status** – see which lights are currently on or off
- **Simple and clean interface** – easy to use for teachers and students
- **Wireless connection** – the app and the ESP32 communicate over Wi-Fi

---

## 🛠️ Tech Stack

### Software
| Category | Technology |
|---|---|
| Mobile App | Flutter |
| Language (App) | Dart |
| Language (Hardware) | C/C++ |

### Hardware
| Component | Purpose |
|---|---|
| ESP32 Microcontroller | Receives commands from the app and controls the lights |
| Breadboard | Holds and connects the circuit |
| Relay Module / LEDs / Bulbs | The lights being controlled |
| Jumper Wires | Connect the components |

---

## ⚙️ How It Works

1. The user taps a light switch in the **Flutter app**.
2. The app sends the command to the **ESP32** through Wi-Fi.
3. The **ESP32** reads the command and turns the selected light **on or off**.
4. The app shows the updated status of the light.

---

## 🚀 How to Run

### Mobile App
1. **Clone the repository**
   ```bash
   git clone https://github.com/Tr3sh4/iot_light_control.git
   cd iot_light_control
   ```

2. **Install packages**
   ```bash
   flutter pub get
   ```

3. **Run the app**
   ```bash
   flutter run
   ```

### Hardware
1. Wire the bulbs or LEDs to the **ESP32** on the breadboard.
2. Upload the C/C++ code to the ESP32.
3. Connect the ESP32 and your phone to the **same Wi-Fi network**.
4. Open the app and start controlling the lights.

---

## 🪟 Windows Quick Build Fix

If you get Windows linker, CMake, or permission errors, run:

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\windows_build_fix.ps1 -ForceClean
```

This removes old `iot_light_control.exe` and `iot_light_control.ilk` files, runs `flutter clean` and `flutter pub get`, then runs `flutter run --debug -d windows`.
