# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

SmartEVSE v3/v4 is an open-source Electric Vehicle Supply Equipment (EVSE) charge controller. It manages EV charging with smart load balancing, solar charging, RFID, MQTT/REST API, and OCPP 1.6j support. The firmware targets three hardware variants:
- **ESP32** (`release`) — SmartEVSE v3 (ESP32)
- **ESP32-S3** (`v4`) — SmartEVSE v4 with PSRAM and QCA7000 modem
- **CH32V203** (`ch32`) — RISC-V sub-processor for Ethernet/LCD

## Build Commands

```bash
# Build
pio run                          # default (release/v3)
pio run -e v4                    # v4 variant
pio run -e ch32                  # CH32 RISC-V variant

# Flash
pio run -t upload                # flash firmware + bootloader + partitions
pio run -e v4 -t upload

# Build with debug logging
PLATFORMIO_BUILD_FLAGS='-DDBG=1' pio run   # Telnet debug output
PLATFORMIO_BUILD_FLAGS='-DDBG=2' pio run   # USB serial debug output
```

Build artifacts land in `.pio/build/<env>/firmware.bin`. Pre-build scripts (`packfs.py`, `replace_mbedtls.py`, `gen_ldscript.py`) run automatically and must complete before compilation.

There are no unit tests. Integration testing is done via the REST API, MQTT, or OCPP after flashing real hardware.

## Architecture

### Key Entry Points

| File | Role |
|------|------|
| `SmartEVSE-3/src/main.cpp` (~4900 lines) | Arduino `setup()`/`loop()`, global state, power management, message dispatch |
| `SmartEVSE-3/src/main.h` | All configuration constants and global variable declarations |
| `SmartEVSE-3/src/evse.c` | Core EVSE state machine — state transitions, PWM control, error handling |
| `SmartEVSE-3/src/esp32.cpp` (~6100 lines) | ESP32 hardware drivers: GPIO, ADC, RTC, PWM, temperature, NVS storage |
| `SmartEVSE-3/src/network_common.cpp` | WiFi, MQTT, REST API, OCPP client, mDNS, OTA updates |

### Communication Layers

Three independent communication paths run in parallel:
1. **Modbus RTU** (`modbus.cpp`) — Reads energy meters and sensorbox via RS485
2. **WiFi stack** (`network_common.cpp` + Mongoose) — HTTP/WebSocket server, REST API, MQTT, OTA
3. **OCPP** (MicroOcpp external lib, enabled with `-DENABLE_OCPP=1`) — Communicates with charge management backend

### Hardware Abstraction

Pin assignments and peripheral configuration differ across hardware revisions (v3.0, v3.1, v4). These are resolved through conditional compilation in `esp32.h` and `esp32.cpp` using `SMARTEVSE_VERSION` (30 or 40). When modifying GPIO or peripheral code, always check which versions are affected.

The v4 hardware includes a QCA7000 HomePlug modem (`qca.cpp/h`) and uses PSRAM. The v3 has no PSRAM.

CH32V003 (`ch32.cpp`, `etherlcd.cpp/h`) is a sub-processor connected over SPI/UART to handle the graphical LCD and Ethernet; the ESP32 communicates with it via the `EtherLCD` abstraction.

### Charging Protocol Stack

- **IEC 61851-1**: CP (Control Pilot) signal generation/detection via PWM — implemented in `evse.c`
- **ISO 20 / DIN**: EXI-encoded messages in `SmartEVSE-3/src/exi2/`
- **OCPP 1.6j**: MicroOcpp library (`SmartEVSE-3/custom_libs/MicroOcpp/`)

### Web UI / Filesystem

Static web assets live in `SmartEVSE-3/data/`. The `packfs.py` pre-build script packs them into a binary blob embedded in firmware using Mongoose's packed FS (`-DMG_ENABLE_PACKED_FS=1`). Do not edit `packfs.c` directly — it is auto-generated.

### Charging Modes

Configured via `MODE` in `main.h` / NVS:
- `0` — Normal (fixed max current)
- `1` — Smart (Modbus load balancing among up to 8 units)
- `2` — Solar (adjusts current based on solar surplus)

## Key Build Flags

```
-DENABLE_OCPP=1            # Enable OCPP 1.6j support
-DSMARTEVSE_VERSION=30/40  # Hardware revision
-DMG_TLS=MG_TLS_MBED       # MBedTLS for HTTPS
-DMG_ENABLE_PACKED_FS=1    # Web UI embedded in firmware
-DDBG=1                    # Telnet debug logging
-DDBG=2                    # USB serial debug logging
```

## Docs

- `docs/hardware.md` — Full hardware reference: MCUs, GPIO assignments, power electronics, sensors, communication interfaces (v3 and v4)
- `docs/building_flashing.md` — Prerequisites and flash procedure
- `docs/REST_API.md` — REST endpoint reference
- `docs/OCPP.md` — OCPP configuration details
- `docs/configuration.md` — All configurable parameters
- `docs/architecture.md` — System architecture overview
- `integrations/` — Home Assistant and ESPHome examples
