# SmartEVSE Hardware Reference

This document covers all hardware components, GPIO assignments, communication interfaces, and peripheral details for SmartEVSE v3 and v4 variants.

---

## MCUs / Processors

| Component | v3 | v4 |
|---|---|---|
| **Primary MCU** | ESP32 (Xtensa dual-core, 240 MHz) | ESP32-S3 (Xtensa dual-core, 240 MHz) |
| **Secondary MCU** | None | CH32V203C8T6 (WCH RISC-V 32-bit, 144 MHz) |
| **PSRAM** | No | Yes (2–8 MB octal-SPI) |

The v4 offloads all real-time analog/PWM work (CP signal, ADC, zero-cross detection) to the CH32V203, which communicates with the ESP32-S3 over a 115,200-baud UART link.

---

## Power Electronics

| Component | Purpose | Control (v3) | Control (v4) |
|---|---|---|---|
| **SSR1** (Solid State Relay) | Main AC contactor — connects/disconnects mains to vehicle | ESP32 GPIO 32 | CH32V203 PB11 |
| **SSR2** | Phase switching contactor (1-phase ↔ 3-phase) | ESP32 GPIO 27 | CH32V203 PB10 |
| **Cable Lock Actuator** | Mechanically locks the EV plug | GPIO 17/18 (v3.0), 10/9 (v3.1) | CH32V203 PA13/PB12/PB13 |
| **PSU** | Converts 110–240 VAC → 3.3/12 VDC | Onboard | Onboard |

---

## Analog / Safety Sensors

| Component | Interface | Purpose |
|---|---|---|
| **CP Pilot circuit** | PWM out + ADC in | IEC 61851-1 state machine (vehicle connect/charge/disconnect); 1 kHz, 0–12 V |
| **PP Pilot** | ADC (12-bit) | Detects cable current rating (13 / 16 / 32 / 63 A) via resistor |
| **NTC Thermistor** | ADC | PCB temperature protection; trips at 65 °C by default |
| **RCM (Residual Current Monitor)** | GPIO input + self-test output | Detects AC leakage > 6 mA DC |
| **Zero-Cross Detector** | Optotriac → GPIO interrupt | Syncs to mains frequency (50/60 Hz); v4: CH32V203 PB8 hardware interrupt |

---

## Communication Interfaces

| Interface | Protocol | Purpose |
|---|---|---|
| **RS485 UART** | Modbus RTU, 9600 baud 8N1 | Reads energy meters (Sensorbox, Eastron, Phoenix, Finder, etc.); multi-EVSE load balancing (up to 8 units) |
| **WiFi** | 802.11 b/g/n (v3) / 802.11ac (v4) | MQTT, REST API, OCPP 1.6j, OTA updates, mDNS |
| **QCA7000 HomePlug modem** | SPI → Power Line Communication | v4 only — ISO 15118 V2G / SLAC handshake for smart charging |
| **Ethernet (optional)** | CH390D MAC/PHY via SPI | 10/100BASE-T wired alternative; v3 via EtherLCD add-on, v4 built-in option |
| **Inter-MCU UART** | 115,200 baud | v4 only — ESP32-S3 ↔ CH32V203 command/status frames |

---

## User Interface

| Component | Details |
|---|---|
| **Graphical LCD** | 128×64 px, SPI (ST7735 / KS0108 compatible) |
| **LCD Backlight** | PWM-controlled brightness |
| **RGB LED** | Three PWM channels (Red, Green, Blue) for status indication |
| **Push Buttons** | 3 navigation buttons |
| **Buzzer** | Optional (v3.1+) |
| **RFID Reader** | Supports RFID cards for access control |

---

## GPIO Assignments

### SmartEVSE v3 — ESP32

#### v3.0

| GPIO | Signal | Direction | Purpose |
|---|---|---|---|
| 36 | TEMP | IN | NTC thermistor (ADC) |
| 39 | CP_IN | IN | Control Pilot sense (ADC) |
| 34 | PP_IN | IN | Proximity Pilot sense (ADC) |
| 35 | LOCK_IN | IN | Cable lock status |
| 32 | SSR1 | OUT | Main contactor |
| 33 | LCD_SDO | BIDIR | SPI MOSI to LCD |
| 26 | LCD_CLK | OUT | SPI SCK to LCD |
| 27 | SSR2 | OUT | Phase switching contactor |
| 14 | LCD_LED | OUT | LCD backlight PWM |
| 12 | LEDB | OUT | LED Blue (PWM) |
| 13 | RCM_FAULT | IN | Residual current fault |
| 23 | RS485_RX | IN | Modbus receive |
| 22 | RS485_DIR | OUT | RS485 direction control |
| 21 | RS485_TX | OUT | Modbus transmit |
| 19 | CP_OUT | OUT | Control Pilot PWM output |
| 18 | ACTB | OUT | Cable actuator B (unlock) |
| 17 | ACTA | OUT | Cable actuator A (lock) |
| 16 | SW_IN | IN | Mode/solar switch input |
| 4 | LEDG | OUT | LED Green (PWM) |
| 2 | LEDR | OUT | LED Red (PWM) |
| 15 | CPOFF | OUT | CP output enable |
| 25 | LCD_A0 | OUT | LCD A0 / ETH_CS (EtherLCD) |
| 5 | LCD_RST | OUT | LCD reset |
| 0 | IO0 | IN/OUT | General I/O / LCD CS (EtherLCD) |

#### v3.1 Pin Changes

| Signal | v3.0 GPIO | v3.1 GPIO |
|---|---|---|
| RCM_FAULT | 13 | 38 |
| ACTA | 17 | 10 |
| ACTB | 18 | 9 |
| SW_IN | 16 | 23 |
| RS485_RX | 23 | 37 |
| BUZZER | — | 18 |
| EXT | — | 13 |

---

### SmartEVSE v4 — ESP32-S3

| GPIO | Signal | Direction | Purpose |
|---|---|---|---|
| 13 | SPI_MOSI | OUT | QCA7000 modem / PSRAM |
| 12 | SPI_MISO | IN | QCA7000 modem |
| 10 | SPI_SCK | OUT | QCA7000 clock |
| 11 | QCA_CS | OUT | QCA7000 chip select |
| 9 | QCA_INT | IN | QCA7000 interrupt |
| 45 | QCA_RESETN | OUT | QCA7000 reset (active low) |
| 43 | USART_TX | OUT | Serial to CH32V203 |
| 44 | USART_RX | IN | Serial from CH32V203 |
| 38 | LCD_SDA | BIDIR | LCD data (HSPI) |
| 39 | LCD_SCK | OUT | LCD clock (HSPI) |
| 41 | LCD_LED | OUT | LCD backlight PWM |
| 1 | LCD_CS | OUT | LCD chip select |
| 8 | WCH_NRST | OUT | CH32V203 reset |
| 17 | WCH_SWDIO | IN/OUT | CH32V203 debug SWDIO |
| 18 | WCH_SWCLK | IN | CH32V203 debug SWCLK |
| 0 | BUTTON1 | IN | Navigation button 1 |
| 2 | BUTTON3 | IN | Navigation button 3 |

---

### SmartEVSE v4 — CH32V203C8T6

#### Port A

| Pin | Signal | Direction | Purpose |
|---|---|---|---|
| PA0 | PP_IN | IN | Proximity Pilot (ADC) |
| PA1 | CP_IN | IN | Control Pilot sense (ADC) |
| PA2 | RS485_TX | OUT | Modbus transmit |
| PA3 | RS485_RX | IN | Modbus receive |
| PA4 | TEMP | IN | Temperature sensor (ADC) |
| PA5 | VCC_EN | OUT | QCA7000 power enable |
| PA6 | LEDR | OUT | LED Red (PWM) |
| PA7 | LEDG | OUT | LED Green (PWM) |
| PA8 | CP_OUT | OUT | Control Pilot PWM (1 kHz) |
| PA9 | USART_RX | IN | Receive from ESP32-S3 |
| PA10 | USART_TX | OUT | Transmit to ESP32-S3 |
| PA13 | SWDIO | IN/OUT | Power panic / SWDIO |
| PA14 | SWCLK | IN | Boot0 select / SWCLK |
| PA15 | CPOFF | OUT | CP output enable |

#### Port B

| Pin | Signal | Direction | Purpose |
|---|---|---|---|
| PB0 | LEDB | OUT | LED Blue (PWM) |
| PB2 | RS485_DIR | OUT | RS485 direction control |
| PB3 | LOCK_IN | IN | Cable lock input |
| PB4 | BUT_SW_IN | IN | LED button (connector) |
| PB5 | SW_IN | IN | Switch input (12-pin plug) |
| PB6 | RCMTEST | OUT | RCM self-test (active low) |
| PB8 | ZC | IN | Zero-cross detect (interrupt) |
| PB9 | RCMFAULT | IN | RCM fault input |
| PB10 | SSR2 | OUT | Phase switching contactor |
| PB11 | SSR1 | OUT | Main contactor |
| PB12 | ACTB | OUT | Cable actuator B (unlock) |
| PB13 | ACTA | OUT | Cable actuator A (lock) |

#### CH32V203 Timers

| Timer | Purpose |
|---|---|
| TIM1 | CP PWM output (PA8, 1 kHz) |
| TIM3 | RGB LED PWM (PA6, PA7, PB0) |
| TIM4 | Zero-cross interrupt, mains cycle tracking |

---

## Optional Add-on: EtherLCD Board (v3.1+)

Adds 10/100 Ethernet to v3 without removing the LCD or buttons.

| Component | Role |
|---|---|
| **CH32V003** (RISC-V, 48 MHz) | Muxes SPI between LCD and Ethernet; monitors buttons |
| **CH390D** Ethernet MAC/PHY | 10BASE-T / 100BASE-TX |

The ESP32 communicates with this board via SPI using a register interface (`REG_LCD_CTL`, `REG_LED_PWM`, etc.).

---

## Charging Protocol Stack

These protocols are implemented in firmware but rely on the hardware interfaces above.

| Protocol | Transport | Purpose |
|---|---|---|
| **IEC 61851-1** | CP PWM + ADC | Basic EV charging state machine (States A–F) |
| **ISO 15118-2 / DIN 70121** | QCA7000 PLC + EXI codec | V2G smart charging (v4 only) |
| **OCPP 1.6j** | WebSocket / HTTPS | Charge management backend integration |
| **MQTT** | TCP/IP | Home automation (Home Assistant, etc.) |
| **REST API** | HTTP port 80 | Local control and monitoring |
| **Modbus RTU** | RS485 | Energy meter readings, multi-EVSE coordination |

---

## v3 vs v4 Comparison

| Feature | v3 | v4 |
|---|---|---|
| Primary MCU | ESP32 | ESP32-S3 |
| Real-time coprocessor | None | CH32V203 |
| PSRAM | No | Yes (2–8 MB) |
| WiFi | 802.11 b/g/n | 802.11ac |
| V2G / HomePlug modem | No | QCA7000 |
| CP PWM source | ESP32 GPIO 19 | CH32V203 PA8 |
| ADC sampling | ESP32 ADC | CH32V203 ADC |
| Zero-cross detect | Software | CH32V203 hardware interrupt |
| SSR control | ESP32 GPIO 32/27 | CH32V203 PB11/PB10 |
| Ethernet | EtherLCD add-on (CH390D) | Integrated option (CH390D) |
| Inter-MCU link | N/A | UART 115,200 baud |

---

## Key Source Files

| Purpose | File |
|---|---|
| v3 GPIO definitions | `src/esp32.h` |
| v4 ESP32-S3 GPIO definitions | `src/esp32.h` |
| v4 CH32V203 GPIO definitions | `src/ch32.h` |
| PWM, LED, ADC drivers | `src/esp32.cpp`, `src/ch32.cpp` |
| Modbus RTU stack | `src/modbus.cpp`, `src/meter.cpp` |
| QCA7000 modem driver | `src/qca.cpp`, `src/qca.h` |
| CH390D Ethernet driver | `src/ch390.cpp`, `src/ch390.h` |
| EtherLCD mux driver | `src/etherlcd.cpp`, `src/etherlcd.h` |
| LCD graphics | `src/glcd.cpp`, `src/glcd.h` |
| Network layer (WiFi, MQTT, OCPP, REST) | `src/network_common.cpp` |
| NVS configuration storage | `src/esp32.cpp` |
| Build configuration | `platformio.ini` |
