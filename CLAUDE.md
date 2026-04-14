# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

KaSe v2: custom ergonomic split fully-wireless keyboard. Evolution of the KaSe (non-split, ESP32-S3) into a split design.

**MCU**: ESP32-S3-DevKitC per half — chosen to stay compatible with the existing KeSp ecosystem:
- [KeSp firmware](https://github.com/mornepousse/KeSp_firmware) — ESP-IDF, TinyUSB, LVGL, FreeRTOS, modular board abstraction
- [KeSp software](https://github.com/mornepousse/KeSp_software) — C# .NET desktop app for remapping, analytics, OTA via USB CDC
- [KaSe PCB](https://github.com/mornepousse/KaSe_PCB) — the original non-split keyboard

**Wireless**: dual radio per half — ESP-NOW (integrated, half-to-half communication) + NRF24L01+ (external SPI module, communication with USB dongle). One NRF24L01+ per half.

**PCB**: Reversible single design (F.Cu/B.Cu) in KiCad 9, fabricated at JLCPCB 2-layer.

**Background**: User started with Lily58, then designed KaSe (ergo non-split), now wants the split experience back but fully wireless.

## Current Schematic State

The active schematic (`KaSe.kicad_sch`) contains:
- ESP32-S3-DevKitC module (two instances U2/U5 = same physical component, reversible PCB)
- 1x NRF24L01+ breakout module (U4) per half
- 33 key switches (SW1-SW33) with BAT54C dual Schottky diodes (anti-ghosting)
- Conn_01x08 header (e-ink display, J1)
- Conn_01x06 header (trackpad, J2, 2.54mm — trackpad mounted flying/free-wired)
- Conn_01x02 (battery, J5)
- LX_LISC_V2 BMS/charger module (J3)
- LEDs 3mm + TPS61040DBV backlight circuit (kept in design)

Power architecture (decided):
- 2x 16340 Li-ion cells in series (550 mAh, 6.0-8.4V)
- 2S/3S USB-C charge module with integrated BMS (LX_LISC_V2, AliExpress, 15W)
- DD4012SA buck DC-DC module (AliExpress) → **3.3V output** → pin 3V3 of DevKitC
- Battery route: BMS load output (6-8.4V) → DD4012SA → 3.3V → DevKitC 3V3 pin
- When USB connected: onboard LDO and DD4012SA both output 3.3V on same rail — no conflict (same voltage)
- Battery voltage measurement: GPIO15 (ADC2_CH4) with switchable resistive divider (100k/47k), GPIO16 as switchable ground (OUTPUT LOW to measure, HIGH-Z to save power). No ADC2/WiFi conflict on ESP32-S3 (adc_oneshot driver handles arbitration).
- E-ink display only (~0 mA between refreshes)
- Design philosophy: AliExpress breakout modules, zero custom SMD power

Key matrix: 7 columns × 5 rows = 35 positions, 33 used
- COL0=GPIO8, COL1=GPIO7, COL2=GPIO39, COL3=GPIO5, COL4=GPIO2, COL5=GPIO42, COL6=GPIO4
- ROW0=GPIO6, ROW1=GPIO37, ROW2=GPIO3, ROW3=GPIO9, ROW4=GPIO10
- GPIO39/42 (JTAG pins) used for COL2/COL5 — safe because DevKitC uses USB-JTAG (GPIO3 pull-up)

SPI bus (shared, with 100Ω series protection resistors on each signal):
- MOSI=GPIO48, MISO=GPIO47, SCK=GPIO45
- SCK on GPIO45 (strapping pin VDD_SPI) — safe: internal pull-down + SPI mode 0 (CPOL=0) = LOW at boot
- NRF24L01: CSN=GPIO35, CE=GPIO36, IRQ=GPIO21
- E-ink display: CS_DISP=GPIO18, DC_DISP=GPIO12, RES_DISP=GPIO17, BUSY=GPIO1

I2C (trackpad TPS43-201A-S): SDA_TRACK=GPIO40, SCL_TRACK=GPIO38
- 100Ω series resistors for protection
- 4.7kΩ pull-ups to +3.3V on SDA_TRACK and SCL_TRACK
- RST_TRACK=GPIO13, RDY_TRACK=GPIO14

Battery measurement: GPIO15 (ADC2_CH4) + GPIO16 (switchable ground for divider)
BMS status: D=GPIO46 (input only, charge status from LX_LISC_V2)
NTC: disconnected from ESP32 (BMS handles thermal protection autonomously)
LED_COM=GPIO11 (backlight circuit)

Peripherals:
- E-ink display (WeAct 1.54" SSD1681) on one half
- Trackpad TPS43-201A-S (capacitive, I2C) on the other half, mounted free-wired via J2 header

## Repository Structure

- `PCB-esp/` — Main KiCad 9 project (the active design)
  - `KaSe.kicad_sch` / `KaSe.kicad_pcb` / `KaSe.kicad_pro` — Schematic, PCB layout, project
  - `key.pretty/` — Active custom footprints: Cherry MX switches (normal + mirror), FPC connector, e-ink module, IPX antenna
  - `MaeLid.pretty/` — Custom footprints: SOD-123 diode, ESP32-S3-DevKitC, logo, NRF24L01
  - `PMW3360.pretty/` — Mixed footprints: Kailh hotswap, TP4056 charger, encoder, micro switch
  - `footprints.pretty/` — Legacy Cherry MX footprints (from Atreus62)
  - `nice-nano.pretty/` — nice!nano footprint (legacy, no longer used)
  - `NRF24L01_/` — NRF24L01 symbol library
  - `DXF/` — Exported layer drawings
  - `Gerbers/` — Gerber fabrication files
  - `jlcpcb/` — JLCPCB production files and BOM
- `dongle/dongle/` — USB dongle KiCad 9 project (receives keystrokes from both halves)
  - `dongle.kicad_sch` / `dongle.kicad_pcb` / `dongle.kicad_pro`
  - ESP32-S3-WROOM-2 + 2x NRF24L01+ + CH340C + CH334R USB hub + AMS1117-3.3
  - Target form factor: 30×35mm (M.2 network card slot)
- `old-backup/` — Previous firmware attempts and docs (reference only, not active)
- `sources/` — Third-party reference materials (WeAct e-paper module)
- `.claude/agent-memory/ergo-keyboard-architect/` — Design decisions archive (WARNING: contains outdated nRF52840-era decisions, needs review)

## Dongle Design

USB dongle that receives keystrokes from both keyboard halves via NRF24L01+ and presents as USB HID to the PC.

**MCU**: ESP32-S3-WROOM-2 (soldered module, not DevKitC)

**Components:**
- 2x NRF24L01+ Breakout — one per keyboard half, shared SPI bus
- CH340C — USB-to-UART for programming/debug
- CH334R — USB 2.0 hub (QSOP-16, crystal-free mode, XI→GND)
- AMS1117-3.3 — LDO 5V USB → 3.3V
- 2x UMH3N — auto-reset circuit (DTR/RTS → EN/IO0)

**USB architecture:**
- Single USB cable → CH334R hub upstream
- Hub port 1 → ESP32-S3 native USB (USB HID in production)
- Hub port 2 → CH340C (flash/debug)
- Ports 3-4 unused (NC)

**CH334R pinout (QSOP-16):**
1=DM4-, 2=DM4+, 3=DM3-, 4=DM3+, 5=DM2-, 6=DM2+, 7=DM1-, 8=DM1+, 9=RST/CDP, 10=DMU-, 11=DMU+, 12=5V, 13=VDD33, 14=GND, 15=XO, 16=XI

**Target size:** 30×35mm including antennas (M.2 network card slot form factor)

## Audit Status (2026-04-13)

Completed:
- [x] GPIO39=COL2, GPIO42=COL5 (routing optimization)
- [x] DC_DISP moved from GPIO46 (input only!) to GPIO12
- [x] D (BMS status) moved from GPIO41 to GPIO46 (input only, correct)
- [x] NTC disconnected from ESP32
- [x] Battery voltage divider: GPIO15 (ADC) + GPIO16 (switchable GND)
- [x] CHIP_PU (EN) no-connect flag added
- [x] I2C pull-ups 4.7kΩ added on SDA_TRACK/SCL_TRACK
- [x] C1 value set to 100nF (e-ink reset filter)
- [x] DD4012SA connected in schematic

Remaining:
- [ ] Verify C1=100nF is set in KiCad (was generic "C")

## Design Notes

- U2 and U5 are the SAME physical ESP32-S3-DevKitC (reversible PCB: U2=MaeLid double-face footprint, U5=PCM standard footprint)
- NRF24L01 (U4) and J1 (e-ink) signals pass through 100Ω series resistors — this creates separate net names in KiCad (e.g., "Net-(U4-CE)" vs "CE") but they ARE electrically connected
- GPIO45/SCK is a strapping pin but safe: pull-down internal + SPI mode 0 = LOW at boot
- ADC2 on ESP32-S3 works with WiFi/ESP-NOW active (adc_oneshot driver handles arbitration)

## Working with KiCad Files

KiCad files (`.kicad_sch`, `.kicad_pcb`) are S-expression text files — they can be read/searched with standard text tools. However, **do not hand-edit these files** unless you understand the format; prefer guiding the user on what to change in KiCad GUI.

Symbol libraries: `sym-lib-table` maps names to `.kicad_sym` / `.lib` files.
Footprint libraries: `fp-lib-table` maps names to `.pretty/` directories.

## Pin Mapping Caution

Always verify pin assignments against the actual KiCad library files in the project, never from memory or web sources. Previous errors were caught where documented pins didn't match the actual library.

## Language

The user communicates in French. Technical terms stay in English (ESB, SPI, GPIO, etc.).
