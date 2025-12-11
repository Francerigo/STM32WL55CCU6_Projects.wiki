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

### Example Usage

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

## Complete Command Table

| Command | Description | Example | Response |
|---------|-------------|---------|----------|
| `c\r\n` | Toggle **Manual ↔ Automatic** mode | `c` + Enter | `"Inserted manual/automatic mode"` |
| `l\r\n` | Toggle **LoRaWAN ↔ UART** transmission | `l` + Enter | `"Inserted LoRaWAN/UART transmission mode"` |
| `t<seconds>\r\n` | Set **transmission period** (seconds) | `t30` + Enter | `"Periodicity set to 30000 ms"` |
| `n<number>\r\n` | Set **samples per average** | `n5` + Enter | `"Now you will read 5 data every cycle"` |
<img width="1171" height="580" alt="command_table" src="https://github.com/user-attachments/assets/7edcce78-47de-44e6-abe2-8cbbc82cc297" />

**Notes:**
- Commands are **case-sensitive**
- No spaces before/after parameters
- Automatic mode is **default** at startup
- LoRaWAN transmission is **default**

---

**Ready to copy-paste into your GitHub README or Wiki!**
