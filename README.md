# BuggyRC

BuggyRC is a remote‑controlled buggy platform with a dedicated transmitter and receiver firmware. The RX side runs on the vehicle and controls motors, servos, and sensor collection. The TX side is the handheld controller with joysticks, buttons, an OLED status display, and a gyroscope mode for motion steering.

![Receiver](images/3.png "Receiver")

![Transmitter](images/2.png "Transmitter")

Video: https://youtu.be/JAMrrkWYFus

## Project Structure
- `RX/` — firmware for the buggy (receiver).
- `TX/` — firmware for the remote controller (transmitter).
- `config.h` — shared radio packet structure and button mapping.

## Receiver (Buggy) Firmware
The receiver controls the vehicle hardware and reports telemetry back to the transmitter:
- Motor control (forward/backward, turn left/right, stop).
- Servo control with joystick or gyro mode.
- GPS reading via TinyGPS (latitude/longitude/time/date).
- Environmental sensing via BME280 (temperature, pressure, humidity, altitude).
- System status codes and LED indicators.
- Automatic radio power adjustment based on latency.

## Transmitter (Controller) Firmware
The transmitter gathers input from the operator and sends control packets:
- Dual joystick control with adjustable speed limits.
- Gyroscope steering mode using MPU6050.
- OLED display for radio range status and system diagnostics.
- Button encoding for control commands and mode switching.
- Bi‑directional RF communication with telemetry ACK payload.

## Hardware & Sensors (from code)
- nRF24L01+ RF module for TX/RX communication.
- MPU6050 gyro/accelerometer (TX).
- SSD1306 OLED display (TX).
- GPS module with TinyGPS (RX).
- BME280 temperature/pressure/humidity sensor (RX).
- DC motors + driver and servo outputs (RX).

## How It Works
- TX reads joystick and gyro data, encodes buttons, and sends packets over RF24.
- RX decodes commands, drives motors/servos, and reports telemetry.
- TX receives ACK payloads and shows status on the OLED display.

## Build Notes
Both TX and RX projects include `platformio.ini` for PlatformIO builds.

## Demo
Video: https://youtu.be/JAMrrkWYFus

