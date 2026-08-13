# ESP32 Gesture-Controlled Mecanum Robot

A two-node wireless control system for a 4-wheel mecanum robot. A **transmitter** ESP32 reads hand orientation from an MPU6050 IMU and streams it over **ESP-NOW** to a **receiver** ESP32, which drives four mecanum wheels through motor drivers — enabling omnidirectional movement (strafing, diagonals, and in-place turns) purely from hand gestures.

## How It Works

1. The transmitter is mounted on the user's hand (or a handheld controller) with an MPU6050 IMU.
2. The MPU6050's onboard DMP (Digital Motion Processor) computes yaw, pitch, and roll.
3. These are constrained to ±90°, then mapped to single-byte values (0–254) and packed into a struct.
4. The struct is broadcast to the receiver's MAC address via **ESP-NOW** (a low-latency, connectionless WiFi protocol — no router/pairing needed).
5. The receiver decodes the packet and, based on threshold ranges on each axis, decides one of 11 movement states (forward, backward, strafe left/right, diagonals, turn left/right, or stop).
6. Each movement state drives the 4 motors independently (direction + PWM speed) so the mecanum wheels produce the corresponding motion.
7. A signal-timeout watchdog stops the robot automatically if no packet is received for 1 second (safety cutoff if the transmitter loses connection or goes out of range).

## Hardware Required

**Transmitter node**
- ESP32 dev board
- MPU6050 IMU (I2C: SDA/SCL)

**Receiver node**
- ESP32 dev board
- 4x DC gear motors (mecanum wheels)
- Motor driver(s) capable of 4 independent H-bridge channels (e.g. 2x L298N or equivalent)
- Robot chassis + power supply for motors

## Wiring — Receiver Motor Pins

| Motor | IN1 | IN2 | Enable (PWM) | PWM Channel |
|---|---|---|---|---|
| Back Right | GPIO 16 | GPIO 17 | GPIO 22 | 4 |
| Back Left | GPIO 18 | GPIO 19 | GPIO 23 | 5 |
| Front Right | GPIO 26 | GPIO 27 | GPIO 14 | 6 |
| Front Left | GPIO 33 | GPIO 25 | GPIO 32 | 7 |

PWM frequency: 1 kHz, 8-bit resolution. Max motor speed is capped at 125 (of 255) in firmware — adjust `MAX_MOTOR_SPEED` in the receiver sketch if you want more headroom.

## Gesture Mapping

The transmitter maps roll → X, pitch → Y, yaw → Z (each 0–254, with ~127 as neutral/center). The receiver interprets these as:

| Condition | Movement |
|---|---|
| X < 75 and Y < 75 | Forward-Left (diagonal) |
| X > 175 and Y < 75 | Forward-Right (diagonal) |
| X < 75 and Y > 175 | Backward-Left (diagonal) |
| X > 175 and Y > 175 | Backward-Right (diagonal) |
| Z > 175 | Turn Right (in place) |
| Z < 75 | Turn Left (in place) |
| Y < 75 | Forward |
| Y > 175 | Backward |
| X > 175 | Strafe Right |
| X < 75 | Strafe Left |
| (none of the above) | Stop |

Tune the `75` / `175` thresholds in the receiver's `OnDataRecv()` function to change gesture sensitivity.

## Repository Contents

| File | Description |
|---|---|
| `ESP32_Gesture_Control_Robot_Transmitter.ino` | Reads MPU6050 orientation via DMP and sends packets over ESP-NOW |
| `ESP32_Gesture_Control_Robot_Receiver.ino` | Receives packets and drives the 4 mecanum motors accordingly |

## Setup

### 1. Install dependencies (Arduino IDE / arduino-cli)
- **ESP32 board package** (Espressif) — install via Boards Manager
- **I2Cdevlib** (`I2Cdev` + `MPU6050_6Axis_MotionApps20`) — [jrowberg/i2cdevlib](https://github.com/jrowberg/i2cdevlib)
- `Wire.h` (bundled with ESP32 core)

### 2. Find your receiver's MAC address
Flash a simple sketch with `WiFi.macAddress()` (or check the receiver's serial output at boot) to get its MAC address.

### 3. Configure the transmitter
Open `ESP32_Gesture_Control_Robot_Transmitter.ino` and update:
```cpp
uint8_t receiverMacAddress[] = {0xB4, 0xBF, 0xE9, 0x0B, 0x64, 0x28}; // replace with your receiver's MAC
```

### 4. Wire the MPU6050 to the transmitter ESP32
Standard I2C: `SDA → GPIO21`, `SCL → GPIO22` (default ESP32 I2C pins), plus `VCC`/`GND`.

### 5. Wire the motor drivers to the receiver ESP32
Follow the pin table above. Double check motor polarity — if a wheel spins the wrong way, swap its IN1/IN2 wires (no code change needed).

### 6. Flash both boards
Upload the receiver sketch to the ESP32 on the robot, and the transmitter sketch to the ESP32 on the controller/glove. Power both on — the robot should respond to hand tilt within a couple of seconds (the MPU6050 briefly calibrates on boot, so keep it still during startup).

## Notes & Possible Improvements

- **Calibration**: `mpu.CalibrateAccel(6)` / `mpu.CalibrateGyro(6)` run on every boot — keep the transmitter still while it starts up for accurate offsets.
- **Range**: ESP-NOW typically works up to ~50–100m line-of-sight depending on antenna and interference; walls/obstacles will reduce this.
- **Safety**: The 1-second `SIGNAL_TIMEOUT` watchdog in the receiver stops all motors if the link drops — don't remove this without adding another failsafe.
- **Speed control**: Currently gestures only trigger fixed-speed movement states (no proportional/analog speed). A future improvement could scale `MAX_MOTOR_SPEED` based on how far the axis value is from neutral.
- **Encryption**: ESP-NOW peer is currently unencrypted (`peerInfo.encrypt = false`) for simplicity — fine for a hobby project, but note it if adapting this for anything sensitive.

## License

Add a license of your choice here (e.g. MIT) before publishing.
