# Humanoid Robot

## Overview
An ESP32-controlled humanoid robot project using a PCA9685 16-channel PWM servo driver for actuator-control expansion. The mechanical body is planned as five printed assemblies.

## Confirmed architecture
- **Main controller:** ESP32
- **Servo driver:** PCA9685, 16-channel
- **Control link:** I2C between ESP32 and PCA9685
- **Actuators:** Servo motors; exact model and quantity to be confirmed from the build

## Hardware inventory

| Component | Status / notes |
|---|---|
| ESP32 development board | Confirmed |
| PCA9685 16-channel PWM driver | Confirmed |
| Servo motors | Used with the driver; exact model and count to be confirmed |
| Servo power supply | Exact voltage/current rating to be confirmed from the selected servos |
| 3D-printed body | Five-part structure planned; final STL files and assembly evidence to be added |
| Sensors / interaction modules | Not yet specified |

## System architecture

```text
          I2C (SDA, SCL)
ESP32 ----------------------> PCA9685
                                |
                       PWM servo outputs
                                |
                         Servo motors

External servo power supply ---> PCA9685 servo power rail
ESP32 ground ------------------- common ground (GND)
```

The ESP32 communicates with the PCA9685 over I2C. The PCA9685 generates the servo-control PWM signals. Servo motors should use a suitable external supply sized for the motors; do not power the servos from the ESP32 3.3 V pin. Connect grounds together and verify the board's power-terminal labels and voltage requirements before wiring. Do not assume a servo voltage until the exact servo model is known.

## Wiring details to verify on the actual prototype

| Signal | Connection |
|---|---|
| ESP32 SDA | PCA9685 SDA |
| ESP32 SCL | PCA9685 SCL |
| ESP32 GND | PCA9685 logic GND |
| External supply positive | PCA9685 servo V+ terminal, within servo/board ratings |
| External supply negative | PCA9685 GND; common ground with ESP32 |

ESP32 I2C pins can vary by board and firmware configuration. Record the actual SDA/SCL GPIO numbers used in the project code rather than assuming a pin mapping.

## Servo channel allocation
Create a channel map after confirming the robot's actual servo layout. Example template:

| PCA9685 channel | Body joint / movement | Servo model |
|---|---|---|
| 0 | To be assigned | To be confirmed |
| 1 | To be assigned | To be confirmed |
| 2 | To be assigned | To be confirmed |
| 3–15 | To be assigned as needed | To be confirmed |

## Firmware
Add the actual ESP32 source code in `src/`. Document:
- Board model and development environment
- PCA9685 library and version
- I2C SDA/SCL GPIO configuration
- Servo frequency and calibrated pulse range, based on the selected servos
- Channel-to-joint mapping
- Implemented movement and interaction functions

## Mechanical assembly
Planned five-part structure:
1. Head assembly
2. Upper body / torso
3. Arms and hands
4. Lower body / pelvis
5. Legs and feet

Add the matching STL files, print settings, fasteners, assembly photos, and any fit adjustments when available.

## Testing and results
Record only movements demonstrated by the completed robot. Include the test setup, observed behaviour, limitations, and safety checks. Do not present planned functions or simulations as physical test results.

## Project files
- `src/` — ESP32 firmware
- `hardware/` — verified wiring diagram, pin map, and bill of materials
- `docs/` — assembly and technical documentation
- `media/` — prototype photos and demonstration video

## Current documentation gaps
- Exact ESP32 board variant
- Servo models and total servo count
- Actual SDA/SCL GPIO assignments
- Servo power supply specifications
- Confirmed PCA9685 channel mapping
- Firmware, circuit image, STL files, and test evidence
