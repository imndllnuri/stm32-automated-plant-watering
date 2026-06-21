# STM32 Automated Plant Watering System

An embedded plant-watering system built on an STM32F103C (Cortex-M3) microcontroller. The system reads soil moisture and water-level sensors via ADC/DMA, displays live readings on an LCD, and drives a pump/relay automatically when soil moisture drops below threshold.

## Hardware / Tools

- **MCU:** STM32F103C(4-6)Tx (STM32F1 family)
- **Firmware:** STM32CubeMX-generated HAL init + hand-written application logic, built with Keil MDK-ARM
- **Simulation:** Proteus schematic/PCB simulation (`proteus/`) with sensor libraries
- **Sensors/Actuators:** Soil moisture sensor, water-level sensor (ADC + DMA), character LCD, relay/pump output (GPIO)

## How it works

- `ReadSensors()` continuously samples soil moisture and water level via ADC (DMA-driven).
- `UpdateLCD()` refreshes the display with current sensor readings.
- The main loop checks water level and soil moisture thresholds and toggles the pump relay (GPIO) automatically — no manual intervention needed.

## Layout

```
Cubemx_keil/    # STM32CubeMX project + Keil MDK-ARM build (Core/Inc, Core/Src, Drivers)
proteus/        # Proteus circuit simulation + sensor libraries
Documents/      # Project writeup (Automated_plant_watering.docx) and demo video (not tracked in git, see .gitignore)
```

## Status

Functional prototype, demoed in `Documents/Video/video1090217950.mp4` (kept local-only, see `.gitignore`).
