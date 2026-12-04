# SoundLight-Sense

An open-source hardware and firmware project that combines **sound** and **light** sensors to create responsive environmental triggers and smart automation systems.

Developed by a Stage 2 Power and Control Engineering student at **Sulaimani Polytechnic University** to bridge academic sensor concepts with practical, accessible open-source control systems.

## Features
- **Dual-Sensor Monitoring:** Reads ambient light intensity (LDR) and real-time sound levels simultaneously.
- **Smart Trigger Logic:** Automatically activates outputs (such as an LED or relay) based on combined sound and light thresholds (e.g., turning on lights when a clap or loud sound is detected in a dark room).
- **Beginner-Friendly & Open Source:** Built using low-cost, widely available microcontrollers and sensor modules.

## Hardware Components
- **Microcontroller:** Arduino Uno / Nano (or ESP32)
- **Light Sensor:** LDR (Photoresistor) + 10kΩ Resistor (or 3-pin LDR module)
- **Sound Sensor:** KY-037 or LM393 Microphone Sound Sensor Module
- **Output:** LED + 220Ω Resistor (or 5V Relay Module)
- **Misc:** Breadboard and Jumper Wires

## Pin Connections (Arduino Uno)
| Component | Sensor Pin | Arduino Pin |
| :--- | :--- | :--- |
| **LDR Light Sensor** | Analog Out (`AO`) | `A0` |
| **Sound Sensor** | Analog Out (`AO`) | `A1` |
| **Output LED / Relay** | Signal (`+`) | `D8` |
| **Power** | `VCC` / `GND` | `5V` / `GND` |

## Getting Started
1. Wire the sensors and output LED according to the pin table above.
2. Open `sound_light_control.ino` in the **Arduino IDE**.
3. Adjust `LIGHT_THRESHOLD` and `SOUND_THRESHOLD` in the code to match your room environment.
4. Upload the sketch to your board and open the **Serial Monitor** (`9600 baud`) to view live sensor readings.

## Roadmap
- [x] Basic analog reading for sound and light sensors
- [x] Combined threshold trigger logic
- [ ] Add noise filtering and moving average smoothing
- [ ] Add ESP32 Wi-Fi dashboard support

## License
This project is open-source and available under the MIT License.
