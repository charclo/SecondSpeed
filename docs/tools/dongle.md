# VESC Express Logger & Klever Interface

## Hardware Design
This device is based on the **VESC Express** hardware. It functions as a data logger, a VESC configuration bridge, and a manager for the Klever battery. It has been extended with an RS485 transceiver to handle the specific wake-up requirements of the battery.

*   **Base Hardware**: VESC Express (ESP32-C3)
*   **Interfaces**:
    *   **CAN**: VESC Communication & Logging
    *   **RS485**: Klever Battery Wake-up (19200 baud)
    *   **BLE**: VESC Tool App Connection & Real-time Stream
    *   **Storage**: SD Card Logging

## System Overview

```mermaid
graph LR
    VESC_Express -- CAN --> VESC_ESC
    VESC_Express -- RS485 --> Klever_Battery
    VESC_Express -- BLE --> Mobile_App
    VESC_Express -- SD_Card --> Logs
```


## Data Logging Format
The dongle streams raw CAN frames in JSON format over the BLE UART characteristic.

```json
{
  "timestamp": 167888800,
  "can_id": "0x201",
  "dlc": 8,
  "payload": "FF 00 A2 3B 00 00 00 00"
}
```
