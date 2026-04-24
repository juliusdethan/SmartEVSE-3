# Energy Meter Modbus Register Reference

Source: `SmartEVSE-3/src/meter.cpp` (`EMConfig[]` array) and `SmartEVSE-3/src/meter.h`.

The SmartEVSE acts as **Modbus RTU Master** and polls the meter as a slave. Three meter instances exist:
- `MainsMeter` — grid/mains measurement
- `EVMeter` — per-EV charge session measurement
- `CircuitMeter` — circuit-level measurement

> **Warning:** The index (row number) of each meter entry is stored in the device's NVS config. Never reorder or insert entries — only append new meters at the end.

---

## Data Types

| Value | Type |
|-------|------|
| `MB_DATATYPE_INT32` | 32-bit signed integer (2 registers) |
| `MB_DATATYPE_FLOAT32` | 32-bit IEEE 754 float (2 registers) |
| `MB_DATATYPE_INT16` | 16-bit signed integer (1 register) |

## Endianness

| Value | Byte order | Word order |
|-------|-----------|-----------|
| `ENDIANESS_LBF_LWF` | Low byte first | Low word first |
| `ENDIANESS_LBF_HWF` | Low byte first | High word first |
| `ENDIANESS_HBF_LWF` | High byte first | Low word first |
| `ENDIANESS_HBF_HWF` | High byte first | High word first |

## Modbus Function Codes

| Code | Meaning |
|------|---------|
| 3 | Read Holding Registers |
| 4 | Read Input Registers |

## Divisor

The `Divisor` field is an exponent: actual value = raw value × 10^Divisor.
Examples: `0` → ×1, `1` → ×10, `-3` → ×0.001, `3` → ×1000.

---

## Meter Register Table

| # | Meter | FC | Data Type | Endianness |
|---|-------|----|-----------|-----------|
| 1 | Sensorbox | 4 | FLOAT32 | HBF_HWF |
| 2 | Phoenix Contact EEM-350-D-MCB | 4 | INT32 | HBF_LWF |
| 3 | Finder 7E.78.8.400.0212 | 4 | FLOAT32 | HBF_HWF |
| 4 | Eastron SDM630 (3-phase) | 4 | FLOAT32 | HBF_HWF |
| 5 | Eastron SDM630 Inverted (3-phase) | 4 | FLOAT32 | HBF_HWF |
| 6 | ABB B23 212-100 | 3 | INT32 | HBF_HWF |
| 7 | SolarEdge SunSpec | 3 | INT16 | HBF_HWF |
| 8 | WAGO 879-30x0 | 3 | FLOAT32 | HBF_HWF |
| 9 | API (software via REST) | 3 | FLOAT32 | HBF_HWF |
| 10 | Eastron SDM (1-phase) | 4 | FLOAT32 | HBF_HWF |
| 11 | Finder 7M.38.8.400.0212 | 4 | FLOAT32 | HBF_HWF |
| 12 | Sinotimer DTS6619 | 4 | INT16 | HBF_HWF |
| 13 | HomeWizard P1 | — | INT16 | HBF_HWF |
| 14 | Schneider iEM3x5x | 3 | FLOAT32 | HBF_HWF |
| 15 | Chint DTSU666 (3-phase) | 3 | FLOAT32 | HBF_HWF |
| 16 | Carlo Gavazzi EM340 | 4 | INT32 | HBF_LWF |
| 17 | Chint DDSU666 (1-phase) | 3 | FLOAT32 | HBF_HWF |
| 18 | (Unused slot) | — | — | — |
| 19 | Custom | 4 | INT32 | LBF_LWF |

---

## Registers per Meter

Registers are hex unless noted. Divisor = 10^x applied to raw value.

### 1 — Sensorbox
Custom protocol, not standard Modbus polling. Uses its own request/receive routine.

---

### 2 — Phoenix Contact EEM-350-D-MCB
Units: 0.1 V / mA / 0.1 W / 0.1 kWh. Max read count: 11.

| Measurement | Register | Divisor | Unit |
|-------------|----------|---------|------|
| Voltage (L1) | 0x0000 | 10^1 | 0.1 V → V |
| Current (L1) | 0x000C | 10^3 | mA → A |
| Power (total) | 0x0028 | 10^1 | 0.1 W → W |
| Energy import | 0x003E | 10^1 | 0.1 kWh |
| Energy export | — | — | — |

---

### 3 — Finder 7E.78.8.400.0212
Units: V / A / W / Wh. Max read count: 127.

| Measurement | Register | Divisor | Unit |
|-------------|----------|---------|------|
| Voltage (L1) | 0x1000 | 10^0 | V |
| Current (L1) | 0x100E | 10^0 | A |
| Power (total) | 0x1026 | 10^0 | W |
| Energy import | 0x1106 | 10^3 | Wh → kWh |
| Energy export | 0x110E | 10^3 | Wh → kWh |

---

### 4 — Eastron SDM630 3-phase
Units: V / A / W / kWh. Max read count: 80.

| Measurement | Register | Divisor | Unit |
|-------------|----------|---------|------|
| Voltage (L1) | 0x0000 | 10^0 | V |
| Current (L1) | 0x0006 | 10^0 | A |
| Power (total) | 0x0034 | 10^0 | W |
| Energy import | 0x0048 | 10^0 | kWh |
| Energy export | 0x004A | 10^0 | kWh |

---

### 5 — Eastron SDM630 Inverted (3-phase)
Same registers as #4. Import/export and sign of power/current are swapped in firmware to correct for inverted meter wiring.

---

### 6 — ABB B23 212-100
Units: 0.1 V / 0.01 A / 0.01 W / 0.01 kWh. Note: RS485 wiring reversed. Max read count: 125.

| Measurement | Register | Divisor | Unit |
|-------------|----------|---------|------|
| Voltage (L1) | 0x5B00 | 10^1 | 0.1 V → V |
| Current (L1) | 0x5B0C | 10^2 | 0.01 A → A |
| Power (total) | 0x5B14 | 10^2 | 0.01 W → W |
| Energy import | 0x5000 | 10^2 | 0.01 kWh |
| Energy export | 0x5004 | 10^2 | 0.01 kWh |

---

### 7 — SolarEdge SunSpec
Units: 0.01 V (16-bit) / 0.1 A (16-bit) / 1 W (16-bit) / 1 Wh (32-bit).

| Measurement | Register | Divisor | Unit |
|-------------|----------|---------|------|
| Voltage (L1) | 40196 | 10^0 | V |
| Current (L1) | 40191 | 10^0 | A |
| Power (total) | 40206 | 10^0 | W |
| Energy import | 40234 | 10^3 | Wh → kWh |
| Energy export | 40226 | 10^3 | Wh → kWh |

---

### 8 — WAGO 879-30x0
Units: V / A / kW / kWh.

| Measurement | Register | Divisor | Unit |
|-------------|----------|---------|------|
| Voltage (L1) | 0x5002 | 10^0 | V |
| Current (L1) | 0x500C | 10^0 | A |
| Power (total) | 0x5012 | 10^-3 | kW → W |
| Energy import | 0x600C | 10^0 | kWh |
| Energy export | 0x6018 | 10^0 | kWh |

---

### 9 — API
Software-fed via REST API; register layout mirrors WAGO but values are supplied externally, not via Modbus polling.

---

### 10 — Eastron SDM (1-phase)
Units: V / A / W / kWh. Max read count: 80.

| Measurement | Register | Divisor | Unit |
|-------------|----------|---------|------|
| Voltage (L1) | 0x0000 | 10^0 | V |
| Current (L1) | 0x0006 | 10^0 | A |
| Power (total) | 0x000C | 10^0 | W |
| Energy import | 0x0048 | 10^0 | kWh |
| Energy export | 0x004A | 10^0 | kWh |

---

### 11 — Finder 7M.38.8.400.0212
Units: V / A / W / Wh.

| Measurement | Register | Divisor | Unit |
|-------------|----------|---------|------|
| Voltage (L1) | 2500 | 10^0 | V |
| Current (L1) | 2516 | 10^0 | A |
| Power (total) | 2536 | 10^0 | W |
| Energy import | 2638 | 10^3 | Wh → kWh |
| Energy export | — | — | — |

---

### 12 — Sinotimer DTS6619
Units: 0.1 V (16-bit) / 0.01 A (16-bit) / 1 W (16-bit) / 1 Wh (32-bit).

| Measurement | Register | Divisor | Unit |
|-------------|----------|---------|------|
| Voltage (L1) | 0x0000 | 10^1 | 0.1 V → V |
| Current (L1) | 0x0003 | 10^2 | 0.01 A → A |
| Power (total) | 0x0008 | 10^0 | W |
| Energy import | 0x0027 | 10^2 | 0.01 kWh |
| Energy export | 0x0031 | 10^2 | 0.01 kWh |

---

### 13 — HomeWizard P1
Network-connected device. No Modbus registers — data is received over WiFi/API, not RS485.

---

### 14 — Schneider iEM3x5x
Units: V / A / kW / kWh. Note: iEM3x50 only supports energy import, no export.

| Measurement | Register | Divisor | Unit |
|-------------|----------|---------|------|
| Voltage (L1) | 0x0BD3 | 10^0 | V |
| Current (L1) | 0x0BB7 | 10^0 | A |
| Power (total) | 0x0BF3 | 10^-3 | kW → W |
| Energy import | 0xB02B | 10^0 | kWh |
| Energy export | 0xB02D | 10^0 | kWh |

---

### 15 — Chint DTSU666 (3-phase)
Units: 0.1 V / mA / 0.1 W / kWh.

| Measurement | Register | Divisor | Unit |
|-------------|----------|---------|------|
| Voltage (L1) | 0x2000 | 10^1 | 0.1 V → V |
| Current (L1) | 0x200C | 10^3 | mA → A |
| Power (total) | 0x2012 | 10^1 | 0.1 W → W |
| Energy import | 0x101E | 10^0 | kWh |
| Energy export | 0x1028 | 10^0 | kWh |

---

### 16 — Carlo Gavazzi EM340
Units: 0.1 V / mA / 0.1 W / 0.1 kWh. Endianness: HBF_LWF (differs from most others).

| Measurement | Register | Divisor | Unit |
|-------------|----------|---------|------|
| Voltage (L1) | 0x0000 | 10^1 | 0.1 V → V |
| Current (L1) | 0x000C | 10^3 | mA → A |
| Power (total) | 0x0028 | 10^1 | 0.1 W → W |
| Energy import | 0x0034 | 10^1 | 0.1 kWh |
| Energy export | 0x004E | 10^1 | 0.1 kWh |

---

### 17 — Chint DDSU666 (1-phase)
Units: 0.1 V / A / kW / kWh.

| Measurement | Register | Divisor | Unit |
|-------------|----------|---------|------|
| Voltage (L1) | 0x2000 | 10^1 | 0.1 V → V |
| Current (L1) | 0x2002 | 10^0 | A |
| Power (total) | 0x2004 | 10^-3 | kW → W |
| Energy import | 0x4000 | 10^0 | kWh |
| Energy export | 0x400A | 10^0 | kWh |

---

### 18 — Unused Slot
Reserved for future meter additions.

---

### 19 — Custom
All registers default to 0. Intended for user-defined meters configured at runtime.
