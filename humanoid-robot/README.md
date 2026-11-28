# Humanoid Robot

## Overview
An ESP32-controlled humanoid robot project using a PCA9685 16-channel PWM servo driver and 16 SG90 micro servo motors. The mechanical body is planned as five printed assemblies.

## Confirmed architecture
- **Main controller:** ESP32
- **Servo driver:** PCA9685, 16-channel
- **Servo count:** 16
- **Servo model:** SG90
- **Control link:** I2C between ESP32 and PCA9685
- **Actuator interface:** PCA9685 PWM outputs, one channel per servo

## Planned robot movements and interaction
The following are planned capabilities, not claims of completed or tested functionality:

1. **Walking** — coordinated leg and body servo sequences.
2. **Hand movement** — arm and hand gestures.
3. **Head movement** — head orientation using assigned servo channels.
4. **Body turning** — coordinated upper-body or waist movement, subject to the final mechanical design.
5. **Sitting / standing** — controlled posture transitions.
6. **Talking with voice** — voice output or speech interaction; the audio hardware and software approach are not yet specified.

Each movement will need a confirmed joint/channel map, safe mechanical limits, and gradual motion testing. Walking and posture changes should be tested with the robot supported and supervised until the mechanism is stable.

## Hardware inventory

| Component | Status / notes |
|---|---|
| ESP32 development board | Confirmed |
| PCA9685 16-channel PWM driver | Confirmed |
| SG90 micro servo motors | 16 confirmed |
| Servo power supply | Must be selected to match the exact SG90 units and the combined load; verify the motor labels/datasheets |
| 3D-printed body | Five-part structure planned; final STL files and assembly evidence to be added |
| Voice/audio module | Not yet specified |
| Sensors / interaction modules | Not yet specified |

## System architecture

```text
          I2C (SDA, SCL)
ESP32 ----------------------> PCA9685 (16 channels)
                                |
                      PWM outputs: CH0–CH15
                                |
                         16 x SG90 servos

Separate, correctly rated servo supply ---> PCA9685 servo power rail
ESP32 ground ------------------------------ common ground (GND)

Voice/audio hardware and control method: to be selected
```

The ESP32 communicates with the PCA9685 over I2C. The PCA9685 provides 16 PWM output channels, matching the 16 SG90 servo motors confirmed for this project.

**Power and handling notes:** Do not power the servos from the ESP32 3.3 V pin. Use a separate regulated servo supply selected for the exact SG90 units and their combined current demand. SG90 variants can differ, so check the labels/datasheets before choosing voltage or current ratings. Connect grounds as required by the board design and verify polarity before powering the circuit. Test the mechanism with the robot safely supported and keep moving linkages clear of fingers and loose wires.

## Wiring details to verify on the actual prototype

| Signal | Connection |
|---|---|
| ESP32 SDA | PCA9685 SDA |
| ESP32 SCL | PCA9685 SCL |
| ESP32 GND | PCA9685 logic GND |
| External servo supply | PCA9685 servo power input, within component ratings |
| Servo supply ground | PCA9685 GND; common ground with ESP32 |
| Voice/audio module | To be selected and documented |

ESP32 I2C pins vary by board and firmware configuration. Record the actual SDA/SCL GPIO numbers from the project code rather than assuming a pin mapping.

## Servo channel allocation

There are 16 SG90 servos and 16 PCA9685 output channels. Fill in the actual body-joint mapping after checking the assembled robot.

| PCA9685 channel | Servo / body joint |
|---|---|
| 0 | SG90 #1 — joint to be identified |
| 1 | SG90 #2 — joint to be identified |
| 2 | SG90 #3 — joint to be identified |
| 3 | SG90 #4 — joint to be identified |
| 4 | SG90 #5 — joint to be identified |
| 5 | SG90 #6 — joint to be identified |
| 6 | SG90 #7 — joint to be identified |
| 7 | SG90 #8 — joint to be identified |
| 8 | SG90 #9 — joint to be identified |
| 9 | SG90 #10 — joint to be identified |
| 10 | SG90 #11 — joint to be identified |
| 11 | SG90 #12 — joint to be identified |
| 12 | SG90 #13 — joint to be identified |
| 13 | SG90 #14 — joint to be identified |
| 14 | SG90 #15 — joint to be identified |
| 15 | SG90 #16 — joint to be identified |

## Firmware
Add the actual ESP32 source code in `src/`. Document:
- Board model and development environment
- PCA9685 library and version
- I2C SDA/SCL GPIO configuration
- PWM frequency and calibrated pulse range, based on the exact servo specifications
- Channel-to-joint mapping for all 16 channels
- Movement sequence implementation and safety limits
- Voice/audio control integration, once selected

## Mechanical assembly
Planned five-part structure:
1. Head assembly
2. Upper body / torso
3. Arms and hands
4. Lower body / pelvis
5. Legs and feet

Add the matching STL files, print settings, fasteners, assembly photos, and fit adjustments when available.

## Testing and results
Record each movement only after it has been demonstrated by the completed robot. Include the test setup, observed behaviour, limitations, and safety checks. Do not present planned functions or simulations as physical test results.

## Project files
- `src/` — ESP32 firmware
- `hardware/` — verified wiring diagram, pin map, and bill of materials
- `docs/` — assembly and technical documentation
- `media/` — prototype photos and demonstration video

## Current documentation gaps
- Exact ESP32 board variant
- SG90 unit specifications and servo supply rating
- Actual SDA/SCL GPIO assignments
- Confirmed channel-to-joint map
- Voice/audio hardware and interaction method
- Firmware, circuit image, STL files, and test evidence
