# KaSe v2 -- USB Dongle

USB dongle that receives keystrokes from both keyboard halves via NRF24L01+ and presents as USB HID to the host PC.

## Architecture

```
PC <--USB--> CH334R hub <--port1--> ESP32-S3 (USB HID native)
                         <--port2--> CH340C (flash/debug UART)

ESP32-S3 <--SPI--> NRF24L01+ #1 <--2.4GHz--> Left half
                   NRF24L01+ #2 <--2.4GHz--> Right half
```

## Components

| Component | Role | Package |
|-----------|------|---------|
| ESP32-S3-WROOM-2 | MCU, USB HID | Module |
| NRF24L01+ (x2) | Wireless RX from each half | Breakout |
| CH334R | USB 2.0 hub, crystal-free | QSOP-16 |
| CH340C | USB-to-UART for programming | SOP-16 |
| AMS1117-3.3 | 5V USB to 3.3V LDO | SOT-223 |
| UMH3N (x2) | Auto-reset (DTR/RTS to EN/IO0) | SOT-363 |

## USB Hub (CH334R)

Single USB cable to PC, split internally:
- **Port 1**: ESP32-S3 native USB (TinyUSB HID in production)
- **Port 2**: CH340C UART (flash and debug)
- **Ports 3-4**: unused

Crystal-free mode: XI pin tied to GND.

## Form Factor

Target: **30 x 35 mm** including antennas, to fit in an M.2 network card slot.

## Power

USB 5V --> AMS1117-3.3 --> 3.3V for ESP32-S3, NRF24L01+, and all logic.

## PCB

- KiCad 9, designed for JLCPCB fabrication
- All SMD except NRF24L01+ breakout headers
