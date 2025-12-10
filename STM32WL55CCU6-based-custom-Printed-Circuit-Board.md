# Custom STM32WL55CCU6 PCB Design

This wiki documents the custom 4-layer printed circuit board designed for the STM32WL55CCU6 LoRaWAN projects in this repository.

## Schematic Overview

The complete schematics are shown below:

![Schematic Page 1](https://github.com/user-attachments/assets/23e84a07-23dc-4daf-acaa-62b830b15349)
![Schematic Page 2](https://github.com/user-attachments/assets/64572825-fc39-4ae3-8cd7-b26438315282)
![Schematic Page 3](https://github.com/user-attachments/assets/cba0509a-0252-4239-bccc-94d0100a8ed4)

**[Full Schematic PDF](https://github.com/user-attachments/files/24083442/Schematic.Prints.PDF)**

## 3D Render

![PCB 3D Render](https://github.com/user-attachments/assets/c2f59232-1022-4286-bd73-7e2f880b3d2b)

## Key Design Features

| Feature | Specification |
|---------|---------------|
| **Layers** | 4-layer PCB with JLCPCB 7628 stackup |
| ![Stackup](https://github.com/user-attachments/assets/5ab32450-4494-449d-9723-d8c397fa3507) | |
| **Clocking** | LSE + **TCXO for HSE** (critical for SubGHz operation) |
| **Power** | LDO regulator (battery/supply up to 5V → 3.3V board supply) |
| **RF Matching** | ST IPD + BGS12P2L6 RF switch |
| **Transmission** | **Low Power (LP) mode** (14 dBm max) per STM32WL55CCU6 datasheet |
| **Dimensions** | Compact design optimized for environmental sensor deployment |

## RF Section Details

**RF Switch Control:**
- **PC13**: TX/RX switching (single control pin)
- **PB8**: RF switch power enable (modified from original R3-to-3V3 connection)

## ⚠️ Critical Design Notes

1. **HSE Clocking is Mandatory**: SubGHz radio will **not function** without proper HSE (TCXO/crystal)
2. **LP Transmission Configuration**: Board optimized for low-power 14 dBm TX
3. **RF Switch Power**: Originally connected via R3 to 3V3, now controlled by PB8 GPIO for power savings
