# Klever Battery Management System (BMS)

## Overview
This section details the communication protocols utilized by the Klever battery pack. The communication is primarily handled via RS485 at baud rate 19200.

!!! warning "High Voltage"
    Klever batteries operate up to 57V. Ensure proper isolation when connecting logic analyzers.

## Pinout Configuration

The main connector is a Rosenberger type.

| Pin | Function | Description |
| :-- | :------- | :---------- |
| 1   | V_BAT+   | Main Positive (44V - 57V) |
| 2   | GND      | Main Ground |
| 3   | CAN_H    | CAN Bus High |
| 4   | CAN_L    | CAN Bus Low |
| 5   | WAKE     | Wake-up signal (12V active high) |

## CAN Bus Protocol

### Heartbeat Packet (ID: 0x100)
Broadcast interval: **100ms**

```c
struct BatteryHeartbeat {
    uint16_t voltage_mv; // Bytes 0-1
    int16_t current_ma;  // Bytes 2-3
    uint8_t soc;         // Byte 4
    uint8_t state;       // Byte 5
    uint16_t checksum;   // Bytes 6-7
};
```
