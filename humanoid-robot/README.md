# Humanoid Robot

## Overview
A humanoid robotics project focused on a 3D-printed mechanical body, actuator control, and embedded-system integration.

## Confirmed project detail
- **Main controller:** ESP32

The ESP32 is the main controller declared for this project. Exact firmware features and tested behaviours will be documented after the source code and prototype details are added.

## Hardware

| Part | Current documentation status |
|---|---|
| ESP32 development board | Confirmed as the main controller |
| Servo driver (PCA9685, 16-channel) | Previously discussed; confirm whether it is present in the final build |
| Servos (SG90 / MG90S) | Previously discussed options; exact model and quantity to be confirmed |
| Power supply / regulator | Previously discussed 7.4 V battery and LM2596 buck-converter arrangement; confirm final ratings and wiring before use |
| 3D-printed body | Separate head, upper body/torso, arms/hands, lower body/pelvis, and legs/feet were discussed as the intended five-part breakdown; final STL files and assembly are still to be added |

**Important:** Components marked “previously discussed” are not being claimed as installed or tested until the actual build is verified. A Raspberry Pi 4/5 was also mentioned in earlier planning, but this README records ESP32 as the main controller based on the current project confirmation.

## System architecture
Current high-level architecture:

```text
ESP32 (main controller)
        |
        +---- Actuator control interface (to be confirmed)
        |
        +---- Sensors / interaction modules (to be confirmed)
        |
        +---- Power system (to be confirmed)
```

If the final build uses a PCA9685 board, document its I2C wiring and servo-channel allocation after checking the actual circuit. Do not connect servo power directly to the ESP32 3.3 V pin.

## Firmware
Add the actual ESP32 source code here. Record:
- Board selection and development environment
- Libraries and versions
- GPIO / I2C pin mapping
- Servo channel mapping, if applicable
- Implemented movement or interaction functions

## Mechanical assembly
Planned documentation structure:
1. Head assembly
2. Upper body / torso
3. Arms and hands
4. Lower body / pelvis
5. Legs and feet

Add the matching STL files, assembly photos, and print settings when available.

## Testing and results
Record only functions demonstrated by the completed robot. Include test setup, observed behaviour, and limitations. Do not present planned features or simulations as physical test results.

## Files to add
- `src/` — ESP32 firmware
- `hardware/` — verified circuit diagram, pin map, and bill of materials
- `docs/` — assembly and technical documentation
- `media/` — prototype photos and demonstration video
