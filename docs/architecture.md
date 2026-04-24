# SmartEVSE System Architecture

## Contents

1. [Hardware Topology](#1-hardware-topology)
2. [System Block Diagram](#2-system-block-diagram)
3. [Charging Modes](#3-charging-modes)
4. [EVSE State Machine](#4-evse-state-machine)
5. [Data Flow: Meter → Current → PWM](#5-data-flow-meter--current--pwm)
6. [Multi-Charger Load Balancing](#6-multi-charger-load-balancing-smart-mode)
7. [Communication Interfaces](#7-communication-interface-summary)
8. [Persistent Configuration](#8-persistent-configuration-nvs)
9. [Source File Map](#9-source-file-map)
10. [Build Matrix](#10-build-matrix)

---

## 1. Hardware Topology

SmartEVSE targets three hardware variants sharing the same core firmware.

### SmartEVSE v3 — Single ESP32

```
┌───────────────────────────────────────────────────┐
│                ESP32 (240 MHz, dual-core)          │
│                                                   │
│  Core 0: EVSE state machine, Modbus, LCD          │
│  Core 1: WiFi / Network stack                     │
│                                                   │
│  PWM out ──► CP pilot signal (GPIO19)             │
│  ADC in  ◄── CP/PP sense, temperature             │
│  GPIO    ──► SSR1, SSR2 contactors                │
│  GPIO    ──► cable actuator (lock/unlock)         │
│  UART    ◄──► RS485 (Modbus RTU)                  │
│  SPI     ──► LCD (GLCD)                           │
│  1-Wire  ◄── RFID reader                          │
│  NVS     ──► settings flash partition             │
└───────────────────────────────────────────────────┘
```

### SmartEVSE v4 — ESP32-S3 + CH32V203

```
┌──────────────────────────┐      ┌──────────────────────────┐
│    ESP32-S3 (240 MHz)    │      │  CH32V203 (144 MHz RISC-V)│
│    + PSRAM               │      │                          │
│                          │      │  CP/PP ADC sampling      │
│  High-level state machine│      │  PWM CP output (PA8)     │
│  WiFi, MQTT, REST        │◄UART►│  Zero-cross detection    │
│  OCPP 1.6j               │      │  RCM monitoring          │
│  ISO 15118 (QCA modem)   │      │  RS485 Modbus slave      │
│  LCD rendering           │      │  SPI → CH390D Ethernet   │
└──────────────────────────┘      └──────────────────────────┘
```

The ESP32-S3 and CH32V203 communicate over UART at 115 200 baud using a
`@VARIABLE:value\n` frame format. The CH32V203 handles all real-time analog
work; the ESP32-S3 owns networking and high-level logic.

### Interconnection Summary

| Link | Parties | Protocol |
|------|---------|----------|
| CP/PP pilot | EVSE ↔ vehicle | IEC 61851-1 PWM |
| Meter bus | EVSE ↔ energy meters | Modbus RTU / RS485 |
| Multi-charger | EVSE master ↔ EVSE nodes | Modbus RTU / RS485 |
| Inter-MCU (v4) | ESP32-S3 ↔ CH32V203 | UART 115 200 baud |
| Ethernet (v4) | CH32V203 ↔ CH390D MAC | SPI |
| Cloud/LAN | EVSE ↔ broker/backend | WiFi (MQTT, OCPP, REST) |

---

## 2. System Block Diagram

```
                    ┌─────────────────────────────────────────┐
                    │            External Services             │
                    │  MQTT broker  OCPP server  NTP server    │
                    └──────────────┬──────────────────────────┘
                                   │ WiFi
┌──────────────────────────────────▼────────────────────────────────┐
│                         SmartEVSE Firmware                        │
│                                                                   │
│  ┌──────────────────┐    ┌──────────────────────────────────────┐ │
│  │  Hardware Layer   │    │           Network Layer              │ │
│  │  esp32.cpp        │    │        network_common.cpp            │ │
│  │  ch32.cpp         │    │                                      │ │
│  │                  │    │  Mongoose HTTP server (port 80)       │ │
│  │  ADC ← CP/PP     │    │  ├─ REST API  /settings /currents    │ │
│  │  PWM → CP out    │    │  ├─ WebSocket /ws  (LCD stream)      │ │
│  │  GPIO → SSR      │    │  └─ OTA firmware update              │ │
│  │  UART → RS485    │    │                                      │ │
│  │  SPI → LCD       │    │  MQTT client                         │ │
│  │  NVS → settings  │    │  ├─ Home Assistant discovery         │ │
│  │  1-Wire → RFID   │    │  └─ cloud.smartevse.nl (optional)    │ │
│  └────────┬─────────┘    │                                      │ │
│           │              │  OCPP 1.6j  (MicroOcpp)              │ │
│  ┌────────▼─────────┐    │  ├─ Authorize / StartTransaction     │ │
│  │  Modbus Layer    │    │  └─ SmartCharging profile            │ │
│  │  modbus.cpp      │    └──────────────────┬───────────────────┘ │
│  │  meter.cpp       │                       │                     │
│  │                  │    ┌──────────────────▼───────────────────┐ │
│  │  Master:         │    │         Core Control Logic            │ │
│  │  ├─ MainsMeter   │    │         main.cpp  +  evse.c           │ │
│  │  ├─ EVMeter      │    │                                      │ │
│  │  ├─ CircuitMeter │    │  EVSE State Machine (A/B/C/B1/modem) │ │
│  │  └─ EVSE nodes   │    │  Current calculation                 │ │
│  │                  │    │  Load balancing (Master/Node)        │ │
│  │  Slave:          │    │  Mode logic (Normal/Smart/Solar)     │ │
│  │  ├─ report state │    │  Thermal protection                  │ │
│  │  └─ recv config  │    │  Delayed charging scheduler          │ │
│  └────────┬─────────┘    └──────────────────────────────────────┘ │
│           └──────────────────────────────────────────────────►    │
│                          Isum, node currents, meter events        │
└───────────────────────────────────────────────────────────────────┘
         │                              │
         ▼                              ▼
   RS485 bus                       EV vehicle
   (meters + nodes)            (CP/PP pilot + SSR)
```

---

## 3. Charging Modes

| Mode | `Mode` value | Behavior |
|------|-------------|----------|
| OFF | –  | Access denied; no PWM or contactor |
| NORMAL | 1 | Fixed `MaxCurrent` up to circuit/mains limits |
| SMART | 3 | Modbus load-balance across up to 8 EVSE nodes |
| SOLAR | 2 | Tracks solar surplus: current = `MaxCurrent − (Isum − ImportCurrent)` |
| PAUSE | 4 | Temporary suspend via MQTT or REST |

In SOLAR mode the EVSE only starts charging when surplus exceeds `StartCurrent`
(default 4 A) and stops after `StopTime` seconds at minimum current. A nonzero
`ImportCurrent` allows a controlled amount of grid draw alongside solar.

---

## 4. EVSE State Machine

States are defined in `src/main_c.h`. Transitions are evaluated every loop
iteration in `main.cpp::StateControl()`.

```
                 ┌──────────────────────────────┐
                 │   STATE_A  (no vehicle)       │◄──────────────┐
                 └─────────────┬────────────────┘               │
                               │ CP drops 12V→9V                 │
                 ┌─────────────▼────────────────┐               │
                 │   STATE_B  (connected)        │               │
                 │   PWM active, SSR off         │               │
                 └─────────────┬────────────────┘               │
       access ON & current OK  │                                 │
                 ┌─────────────▼────────────────┐               │
                 │   STATE_C  (charging)         │               │
                 │   PWM active, SSR on          │   error /     │
                 └─────────────┬────────────────┘   no current  │
                               │ current drops below min         │
                 ┌─────────────▼────────────────┐               │
                 │   STATE_B1 (suspended)        │───────────────┘
                 │   SSR off, PWM still active   │
                 └──────────────────────────────┘

  ISO 15118 path (v4 only):
  STATE_B → STATE_MODEM_REQUEST (0 % PWM)
          → STATE_MODEM_WAIT    (5 % PWM, handshake in progress)
          → STATE_MODEM_DONE    (SoC extracted) → STATE_C
          → STATE_MODEM_DENIED  (auth failed, re-plug required)
```

### Error Flags (`ErrorFlags` bitmask)

| Bit | Constant | Condition |
|-----|----------|-----------|
| 0x01 | `LESS_6A` | Available current < 6 A |
| 0x02 | `CT_NOCOMM` | Mains meter comms lost |
| 0x04 | `TEMP_HIGH` | PCB temperature above `MaxTemp` (default 65 °C) |
| 0x08 | `EV_NOCOMM` | EV meter comms lost |
| 0x10 | `RCM_TRIPPED` | Residual current > 6 mA DC |
| 0x20 | `RCM_TEST` | RCM self-test in progress |
| 0x40 | `CIRCUIT_NOCOMM` | Circuit meter comms lost |

Any nonzero `ErrorFlags` prevents a transition into STATE_C.

---

## 5. Data Flow: Meter → Current → PWM

```
  RS485 / Modbus RTU (~1 s poll)         REST POST /currents
           │                                      │
           ▼                                      │
  Meter::ResponseToMeasurement()                  │
  Irms[L1, L2, L3] per meter                      │
           │                                      │
           └────────────────────┬─────────────────┘
                                ▼
                   Isum = Σ Irms (all mains phases)

                                │
                                ▼
              ┌─────────────────────────────────┐
              │       Current Calculation        │
              │                                 │
              │  NORMAL:  min(MaxCurrent,        │
              │               MaxCircuit)        │
              │                                 │
              │  SMART:   IsetBalanced           │
              │           (from master node)     │
              │                                 │
              │  SOLAR:   MaxCurrent             │
              │           − (Isum − Import       │
              │              Current)            │
              │                                 │
              │  Clamp: MinCurrent ≤ I ≤         │
              │         MaxCurrent               │
              │                                 │
              │  Override: OverrideCurrent       │
              │  from MQTT/REST takes priority   │
              └─────────────────┬───────────────┘
                                │ ChargeCurrent (A × 10)
                                ▼
              PWM duty = ChargeCurrent / 0.6  (%)

              0 %      → STATE_A signal (no vehicle)
              5 %      → ISO 15118 handshake
              10–96 %  → 6 A – 80 A charge offer
              100 %    → contactor ON, no PWM

                                │
                                ▼
              CP pilot signal — 1 kHz square wave
                                │
                                ▼
              SSR1 / SSR2 contactors → AC power to EV
```

---

## 6. Multi-Charger Load Balancing (Smart Mode)

Up to eight EVSE units share one RS485 bus. One unit acts as **Master**
(`LoadBl = 1`); the others are **Nodes** (`LoadBl = 2–8`).

```
  Master EVSE                                Node EVSEs
  ┌──────────────────────────┐             ┌──────────────────────┐
  │ Poll MainsMeter (Modbus) │             │ Report status        │
  │ Isum = total grid draw   │             │  Reg 0x0000: state,  │
  │                          │             │  current, error      │
  │ CalcBalancedCurrent():   │             │  Reg 0x0100: node    │
  │  Available = MaxMains    │             │  config              │
  │             − Isum       │◄────────────│                      │
  │  Distribute among active │  node status│                      │
  │  nodes by state & minimum│  every ~1 s │                      │
  │                          │             │                      │
  │ BroadcastCurrent():      │────────────►│ Apply allocated      │
  │  Modbus write 0x0200–    │  allocation │ current → SetCPDuty()│
  │  0x0217 to all nodes     │             └──────────────────────┘
  └──────────────────────────┘

  Modbus addresses: master = 1, nodes = 2–8 (configurable)
  Broadcast registers 0x0200–0x0217 carry system-wide config
  (mode, grid type, meter addresses, etc.) to all nodes.
```

---

## 7. Communication Interface Summary

| Interface | Protocol | Baud / port | Files | Purpose |
|-----------|----------|-------------|-------|---------|
| RS485 | Modbus RTU 8N1 | 9 600 | `modbus.cpp`, `meter.cpp` | Meters + inter-charger bus |
| WiFi | HTTP / WebSocket | 80 | `network_common.cpp` | REST API, web UI, OTA |
| WiFi | MQTT | 1883 / 8883 | `network_common.cpp` | HA integration, cloud stats |
| WiFi | OCPP 1.6j (WebSocket) | configurable | MicroOcpp | Charge management backend |
| SPI | LCD controller | – | `glcd.cpp` | Local graphical display |
| 1-Wire | RFID reader | – | `OneWire.cpp` | Card authentication |
| UART | Inter-MCU (v4) | 115 200 | `esp32.cpp`, `ch32.cpp` | ESP32-S3 ↔ CH32V203 |
| SPI | CH390D Ethernet (v4) | – | `ch390.cpp`, `etherlcd.cpp` | Wired Ethernet + LCD mux |
| GPIO/SPI | QCA7000 modem (v4) | – | `qca.cpp` | ISO 15118 PLC signaling |

### REST Endpoints

| Method | Path | Purpose |
|--------|------|---------|
| GET | `/settings` | Full JSON status dump |
| POST | `/settings` | Set mode, current, C2, backlight, solar params |
| POST | `/currents` | Inject mains phase currents (API meter mode) |
| POST | `/ev_meter` | Inject EV meter readings |
| POST | `/rfid` | Simulate RFID swipe |
| POST | `/reboot` | Reboot device |
| GET/POST | `/ws` | WebSocket — live LCD image + button control |
| POST | `/color_*` | Set LED colors per mode |

### MQTT Topics (standard mode)

| Topic | Direction | Content |
|-------|-----------|---------|
| `{prefix}/status` | publish | JSON status (all state) |
| `{prefix}/set/mode` | subscribe | Set charging mode |
| `{prefix}/set/current` | subscribe | Set current override |
| `homeassistant/{domain}/{prefix}-{entity}/config` | publish | HA discovery |

---

## 8. Persistent Configuration (NVS)

Settings are stored in the `"settings"` NVS namespace on the flash partition.
They are read at boot by `esp32.cpp::read_settings()` and written on any change
by `esp32.cpp::write_settings()`.

| Category | Example keys |
|----------|-------------|
| Charging limits | `MaxMains`, `MaxCurrent`, `MinCurrent`, `MaxCircuit` |
| Mode & access | `Mode`, `Access`, `LoadBl`, `RFIDReader` |
| Solar | `StartCurrent`, `StopTime`, `ImportCurrent` |
| Metering | `MainsMeter`, `EVMeter`, `CircuitMeter`, `*Address`, `EMCustom_*` |
| Hardware | `Config` (fixed/socket), `Lock`, `Switch`, `RCmon`, `EnableC2` |
| Network | `WiFiMode`, `MQTTHost`, `AutoUpdate` |
| UI | `LCDlock`, `BacklightSet`, `MaxTemp` |

Modbus registers `0x0200–0x0217` mirror a subset of these settings and are
broadcast to all nodes every cycle so the fleet shares the same parameters.

---

## 9. Source File Map

```
SmartEVSE-3/src/
├── main.cpp            State machine, charging logic, load balancing, LCD menu
├── main.h              Global variable declarations (Mode, MaxCurrent, State, …)
├── main_c.h            C-compatible constants: STATE_*, error flags, PWM values
├── evse.c              ADC ISR, CP/PP pilot measurement, DMA circular buffers
│
├── esp32.cpp           GPIO, ADC, NVS, PWM, temperature — ESP32 HAL
├── esp32.h             Pin definitions, hardware-version guards
├── ch32.cpp / ch32.h   GPIO init and pin definitions for CH32V203 target
│
├── modbus.cpp          Modbus RTU master/slave framing, broadcast to nodes
├── meter.cpp / meter.h Meter types, register maps, Irms/energy decoding
│
├── network_common.cpp  Mongoose HTTP/WS, REST handlers, MQTT, OCPP glue, OTA
├── network_common.h    External declarations for network layer
├── tcp.cpp / ipv6.cpp  Low-level socket and IPv6 helpers
│
├── qca.cpp / qca.h     QCA7000 HomePlug modem driver (v4, ISO 15118)
├── ch390.cpp           CH390D Ethernet MAC/PHY driver (v4)
├── etherlcd.cpp / .h   CH32V003 SPI mux for Ethernet + LCD add-on board (v4)
│
├── glcd.cpp / glcd.h   SPI LCD graphics driver
├── font.cpp / font2.cpp Bitmap font data
│
├── OneWire.cpp         1-Wire protocol implementation
├── OneWireESP32.cpp    ESP32 RMT-accelerated 1-Wire variant
├── wchisp.cpp          WCH in-system programmer (OTA to CH32, v4)
│
├── mongoose.c / .h     Embedded HTTP/MQTT/WebSocket library (vendored)
├── exi2/               EXI codec for ISO 20 / DIN 70121 messages
└── utils.cpp / utils.h Miscellaneous helpers
```

---

## 10. Build Matrix

| Environment | MCU | Key compile flags | Role |
|-------------|-----|-------------------|------|
| `release` (default) | ESP32 | `SMARTEVSE_VERSION=30` | SmartEVSE v3 production build |
| `v4` | ESP32-S3 + CH32V203 | `SMARTEVSE_VERSION=40`, `MODEM=1`, `BOARD_HAS_PSRAM` | SmartEVSE v4 production build |
| `ch32` | CH32V203 | `CH32V20x`, no Mongoose | Standalone RISC-V sub-node |

All ESP32 environments share:

```
-DENABLE_OCPP=1           # OCPP 1.6j support
-DMG_ENABLE_PACKED_FS=1   # Web UI embedded in firmware binary
-DMG_TLS=MG_TLS_MBED      # MbedTLS for HTTPS / MQTT-TLS
-DNDEBUG                  # Assertions off
```

Debug logging is opt-in at compile time:

```
-DDBG=1   # Telnet debug output
-DDBG=2   # USB serial debug output
```

Pre-build scripts run automatically before compilation:

| Script | Purpose |
|--------|---------|
| `packfs.py` | Packs `data/` web assets into `packfs.c` for embedded FS |
| `replace_mbedtls.py` | Swaps in pre-compiled MbedTLS libraries |
| `gen_ldscript.py` | Generates linker script for partition layout |
| `make_ch32.py` | Compiles CH32 firmware and embeds it (v4 only) |
