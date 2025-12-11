# UART2 Command Interface

## Connection Methods

Users can interface with the board through **UART2** using:

| Method | Connection Details |
|--------|--------------------|
| **UART-to-USB Converter** | Connect directly to external UART2 TX/RX pins on board headers |
| **ST-Link V2-1** | Use default STDC-14 connector (virtual COM port) |

## Terminal Setup (Windows - TeraTerm)

1. **Connect** ST-Link to board and power up
2. **Open TeraTerm** → Select COM port (ST-Link Virtual COM)
3. **Configure Serial Port** (Setup → Serial Port):
   - **Baud Rate**: `115200`
   - **Data**: 8 bit
   - **Parity**: None
   - **Stop**: 1 bit
4. **Configure Terminal** (Setup → Terminal):
   - **New-line Receive**: `Auto`
   - **New-line Transmit**: `CR+LF` (≡ `\r\n`)

## Command Transmission

**All commands end with `\r\n`** (automatically added by Enter key when New-line Transmit = CR+LF).

# Complete Command Interface (Board + COZIR-LP Sensor)

## Board Commands (UART2)

| Command | Description | Example | Response |
|---------|-------------|---------|----------|
| `c\r\n` | Toggle **Manual ↔ Automatic** mode | `c` + Enter | `"Inserted manual/automatic mode"` |
| `l\r\n` | Toggle **LoRaWAN ↔ UART** transmission | `l` + Enter | `"Inserted LoRaWAN/UART transmission mode"` |
| `t<seconds>\r\n` | Set **transmission period** (seconds) | `t30` + Enter | `"Periodicity set to 30000 ms"` |
| `n<number>\r\n` | Set **samples per average** | `n5` + Enter | `"Now you will read 5 data every cycle"` |

---

## COZIR-LP Sensor Commands

**All sensor commands are received through UART2 and forwarded through UART1. They all use `\r\n` termination.**

### Operating Modes (K Command)

| Mode | Command | Description |
|------|---------|-------------|
| **Mode 0** | `K 0\r\n` | **Sleep**: No measurements, immediate command response |
| **Mode 1** | `K 1\r\n` | **Streaming**: 2 readings/sec (factory default) |
| **Mode 2** | `K 2\r\n` | **Polling**: Measurements on request only (**used by this project**) |

### CO2 Measurement Commands

| Command | Description | Example Response |
|---------|-------------|------------------|
| `Z\r\n` | **Filtered CO2** (recommended) | ` Z 00521` (521 ppm × scaling factor) |
| `z\r\n` | **Unfiltered/raw CO2** | ` z 00521` |
| `. \r\n` | **Scaling factor** | ` . 00001` (×1 for this sensor) |

### Digital Filter Control

The sensor has an **internal digital low-pass filter**. Users can read filtered output and customize the filter parameter.

**Filtered concentration** \(R_f\) is calculated from:
- Previous filtered reading: \(R_{f_{-1}}\)
- Current non-filtered reading: \(R_{nf}\)
- Filter parameter: \(d\)

$$\[ R_f = \frac{R_{nf}-R_{f_{-1}}}{d}+R_{f_{-1}} \]\[web:4\]

| Command | Description | Range | Example |
|---------|-------------|-------|---------|
| `A <value>\r\n` | **Set filter strength** | 0-255 (default: 16) | `A 128\r\n` → ` A 00128` |
| `a\r\n` | **Read filter strength** | 0-255 | `a\r\n` → ` a 00128` |

**Higher values = more filtering (slower response, less noise)**

### Key Calibration Commands

| Command | Description | Example |
|---------|-------------|---------|
| `G\r\n` | **Zero in fresh air** (~400 ppm CO₂) | `G\r\n` → ` G 33000` |
| `U\r\n` | **Zero in nitrogen** (0 ppm CO₂) | `U\r\n` → ` U 32767` |
| `X <ppm>\r\n` | **Zero in known gas** | `X 1000\r\n` → ` X 33000` |
| `F <reported> <actual>\r\n` | **Fine tune zero** | `F 410 400\r\n` → ` F 33000` |

### Usage Examples

### Toggle between automatic/manual mode
c[Enter]
→ "Inserted manual mode" (or "Inserted automatic mode")

### Toggle LoRaWAN/UART transmission
l[Enter]
→ "Inserted LoRaWAN transmission mode" (or "UART mode")

### Set transmission period to 30 seconds
t30[Enter]
→ "Periodicity set to 30000 ms"

### Set 5 samples per average
n5[Enter]
→ "Now you will read 5 data every cycle"

### Automatic Mode (Default)
### Board automatically sends: K 2\r\n
→ K 00002 (sensor polling mode)

### Board requests filtered CO2: Z\r\n
→ Z 00521 (521 ppm filtered)


### Manual Mode

### K 2\r\n → K 00002 (set polling mode)
### Z\r\n → Z 00521 (filtered CO2 = 521 ppm)
### z\r\n → z 00523 (raw CO2 = 523 ppm)
### A 64\r\n → A 00064 (set stronger filter)

## Complete Command Table

<img width="900" height="450" alt="command_table" src="https://github.com/user-attachments/assets/7edcce78-47de-44e6-abe2-8cbbc82cc297" />

Please consider that there are a lot of commands, different from the basic ones reported here, which can be found in t

**Notes:**
- Commands are **case-sensitive**
- No spaces before/after parameters
- Automatic mode is **default** at startup
- LoRaWAN transmission is **default**
- **Scaling factor** is typically ×1 (check with `.` command)
- **Mode 2 (polling)** used by this project for low-power operation
- All responses have **leading space** (e.g., `" Z 00521"`)