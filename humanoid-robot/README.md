# Humanoid Robot

## Overview
An ESP32-controlled humanoid robot project using a PCA9685 16-channel PWM servo driver. The mechanical body is planned as five printed assemblies.

## Confirmed architecture
- **Main controller:** ESP32
- **Servo driver:** PCA9685, 16-channel
- **Servo count:** 16
- **Control link:** I2C between ESP32 and PCA9685
- **Actuators:** 16 servo motors; exact model and joint assignments to be documented

## Hardware inventory

| Component | Status / notes |
|---|---|
| ESP32 development board | Confirmed |
| PCA9685 16-channel PWM driver | Confirmed |
| Servo motors | 16 confirmed; exact model not yet specified |
| Servo power supply | Exact voltage/current rating to be confirmed from servo specifications and measured load |
| 3D-printed body | Five-part structure planned; final STL files and assembly evidence to be added |
| Sensors / interaction modules | Not yet specified |

## System architecture

```text
          I2C (SDA, SCL)
ESP32 ----------------------> PCA9685 (16 channels)
                                |
                      PWM outputs: CH0–CH15
                                |
                         16 servo motors

External, correctly rated servo supply ---> PCA9685 servo power rail
ESP32 ground ------------------------------ common ground (GND)
```

The ESP32 communicates with the PCA9685 over I2C. The PCA9685 provides 16 PWM output channels, matching the 16-servo count confirmed for this project.

**Power note:** Do not power the servo motors from the ESP32 3.3 V pin. Use a separate regulated servo supply selected from the exact servo voltage specifications and the expected combined current demand. Confirm the supply, wiring, connectors, and board ratings before powering the assembly. Keep the controller and driver grounds common as required by the board design. Do not assume a servo voltage until the exact servo model is known.

## Wiring details to verify on the actual prototype

| Signal | Connection |
|---|---|
| ESP32 SDA | PCA9685 SDA |
| ESP32 SCL | PCA9685 SCL |
| ESP32 GND | PCA9685 logic GND |
| External servo supply | PCA9685 servo power input, within component ratings |
| Servo supply ground | PCA9685 GND; common ground with ESP32 |

ESP32 I2C pins vary by board and firmware configuration. Record the actual SDA/SCL GPIO numbers from the project code rather than assuming a pin mapping.

## Servo channel allocation

There are 16 servos and 16 PCA9685 output channels. Fill in the actual body-joint mapping after checking the assembled robot.

| PCA9685 channel | Servo / body joint |
|---|---|
| 0 | To be identified |
| 1 | To be identified |
| 2 | To be identified |
| 3 | To be identified |
| 4 | To be identified |
| 5 | To be identified |
| 6 | To be identified |
| 7 | To be identified |
| 8 | To be identified |
| 9 | To be identified |
| 10 | To be identified |
| 11 | To be identified |
| 12 | To be identified |
| 13 | To be identified |
| 14 | To be identified |
| 15 | To be identified |

## Firmware
Add the actual ESP32 source code in `src/`. Document:
- Board model and development environment
- PCA9685 library and version
- I2C SDA/SCL GPIO configuration
- Servo frequency and calibrated pulse range, based on the selected servo datasheet
- Channel-to-joint mapping for all 16 channels
- Implemented movement and interaction functions

## Mechanical assembly
Planned five-part structure:
1. Head assembly
2. Upper body / torso
3. Arms and hands
4. Lower body / pelvis
5. Legs and feet

Add the matching STL files, print settings, fasteners, assembly photos, and fit adjustments when available.

## Testing and results
Record only movements demonstrated by the completed robot. Include the test setup, observed behaviour, limitations, and safety checks. Do not present planned functions or simulations as physical test results.

## Project files
- `src/` — ESP32 firmware
- `hardware/` — verified wiring diagram, pin map, and bill of materials
- `docs/` — assembly and technical documentation
- `media/` — prototype photos and demonstration video

## Current documentation gaps
- Exact ESP32 board variant
- Exact servo model and rated voltage
- Servo power supply specifications
- Actual SDA/SCL GPIO assignments
- Confirmed channel-to-joint map
- Firmware, circuit image, STL files, and test evidence
