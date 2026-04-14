# KaSe v2

Custom ergonomic split fully-wireless keyboard, designed in KiCad 9.

Evolution of the [KaSe](https://github.com/mornepousse/KaSe_PCB) (non-split, ESP32-S3) into a split design.

## Architecture

Each keyboard half is an independent unit:

- **MCU**: ESP32-S3-DevKitC
- **Wireless**: ESP-NOW (half-to-half) + NRF24L01+ (half-to-dongle)
- **Keys**: 33 Cherry MX switches, 7x5 matrix with BAT54C anti-ghosting diodes
- **Display**: WeAct 1.54" e-ink (SSD1681) on one half
- **Trackpad**: TPS43-201A-S capacitive touchpad (I2C) on the other half, free-wired
- **Power**: 2x 16340 Li-ion cells in series (6.0-8.4V) with USB-C BMS charging
- **PCB**: Reversible single design (same PCB for left and right hand)

A [USB dongle](dongle/) receives keystrokes from both halves via NRF24L01+ and presents as USB HID to the PC.

## Power

```
2x 16340 (6-8.4V) --> LX_LISC_V2 BMS (USB-C 2S charge)
                            |
                       DD4012SA buck --> 3.3V --> ESP32-S3 + NRF + peripherals
```

Battery voltage measurement via switchable resistive divider (GPIO15 ADC + GPIO16 ground switch) for zero quiescent current.

## Pin Mapping

| Function | GPIOs |
|----------|-------|
| Matrix COL0-6 | 8, 7, 39, 5, 2, 42, 4 |
| Matrix ROW0-4 | 6, 37, 3, 9, 10 |
| SPI (shared) | MOSI=48, MISO=47, SCK=45 |
| NRF24L01 | CSN=35, CE=36, IRQ=21 |
| E-ink | CS=18, DC=12, RES=17, BUSY=1 |
| Trackpad I2C | SDA=40, SCL=38, RST=13, RDY=14 |
| Battery | ADC=15, GND_SW=16 |
| BMS status | D=46 |
| Backlight | LED_COM=11 |

## PCB

- KiCad 9, 2-layer, fabricated at JLCPCB
- Reversible design: same board for left and right half (F.Cu/B.Cu)
- Custom footprints in `key.pretty/` and `MaeLid.pretty/`

## Ecosystem

Part of the KeSp keyboard ecosystem:

- [KeSp firmware](https://github.com/mornepousse/KeSp_firmware) -- ESP-IDF, TinyUSB, LVGL, FreeRTOS
- [KeSp software](https://github.com/mornepousse/KeSp_software) -- C# .NET desktop app (remapping, analytics, OTA)
- [KaSe PCB v1](https://github.com/mornepousse/KaSe_PCB) -- original non-split keyboard

## License

Hardware design files.
