# SmartEVSE Bill of Materials

Bills of materials for SmartEVSE v3, v4, and the optional EtherLCD add-on board. Quantities are per unit unless noted. Component values marked **TBD** require schematic verification.

---

## SmartEVSE v3 (ESP32)

### Microcontrollers & Modules

| Ref | Component | Description | Package | Qty |
|-----|-----------|-------------|---------|-----|
| U1 | ESP32 module | Xtensa dual-core 240 MHz, 4 MB flash, integrated WiFi/BT | ESP32-WROOM-32 or ESP32-WROVER | 1 |

### Power Supply

| Ref | Component | Description | Spec | Qty |
|-----|-----------|-------------|------|-----|
| PSU1 | AC-DC converter module | 110–240 VAC → 3.3 V / 12 VDC | ≥ 1 A at 3.3 V | 1 |
| SSR1 | Solid State Relay | Main AC contactor; connects/disconnects mains to vehicle | 40 A, 240 VAC, 3–32 VDC control | 1 |
| SSR2 | Solid State Relay | Phase switching contactor (1-phase ↔ 3-phase) | 40 A, 240 VAC, 3–32 VDC control | 1 |

### Control Pilot (CP) Circuit

| Ref | Component | Description | Value / Spec | Qty |
|-----|-----------|-------------|--------------|-----|
| R_CP1 | Resistor | CP pilot series resistor (+ 12 V side) | 1 kΩ, 1% | 1 |
| R_CP2 | Resistor | CP pilot pull-down / state B | 2.74 kΩ, 1% | 1 |
| D_CP1 | Diode | CP pilot diode (IEC 61851-1) | 1N4148 or equivalent | 1 |
| OPT1 | Optotriac / Comparator | CP signal conditioning / zero-cross input | TBD | 1 |

### Proximity Pilot (PP) Circuit

| Ref | Component | Description | Value | Qty |
|-----|-----------|-------------|-------|-----|
| R_PP1 | Resistor | PP sense pull-up | 470 Ω | 1 |

### Temperature Sensing

| Ref | Component | Description | Value | Qty |
|-----|-----------|-------------|-------|-----|
| RT1 | NTC Thermistor | PCB temperature monitoring; trips at 65 °C default | 10 kΩ NTC, B = 3950 K | 1 |
| R_NTC1 | Resistor | NTC divider resistor | 10 kΩ | 1 |

### Residual Current Monitor (RCM)

| Ref | Component | Description | Spec | Qty |
|-----|-----------|-------------|------|-----|
| RCM1 | RCM module | Detects AC leakage > 6 mA DC | e.g. RC-1A or equivalent | 1 |

### Zero-Cross Detector

| Ref | Component | Description | Spec | Qty |
|-----|-----------|-------------|------|-----|
| OPT2 | Optotriac | Mains zero-cross detection; drives GPIO interrupt | MOC3021 or equivalent | 1 |
| R_ZC1 | Resistor | Current limit for optotriac LED | 4.7 kΩ, 0.5 W | 1 |

### RS485 / Modbus Interface

| Ref | Component | Description | Package | Qty |
|-----|-----------|-------------|---------|-----|
| U2 | RS485 transceiver | Half-duplex RS485; DIR pin controlled by GPIO | MAX3485 / SN65HVD1780 or equivalent | 1 |
| R_RS1 | Resistor | RS485 line termination (optional, end-of-bus only) | 120 Ω | 1 |

### Cable Lock Actuator

| Ref | Component | Description | Spec | Qty |
|-----|-----------|-------------|------|-----|
| M1 | Cable lock actuator | Solenoid or motor to lock EV plug; v3.0: GPIO 17/18, v3.1: GPIO 10/9 | 12 V DC | 1 |
| D1 | Flyback diode | Protects MOSFET / driver from inductive kickback | 1N4004 or equivalent | 1 |

### User Interface

| Ref | Component | Description | Spec | Qty |
|-----|-----------|-------------|------|-----|
| LCD1 | Graphical LCD | 128 × 64 px, SPI interface | ST7735 or KS0108 compatible | 1 |
| LED1 | RGB LED | Status indicator, PWM-controlled | 5 mm or SMD common-cathode RGB | 1 |
| R_R, R_G, R_B | Resistors | Current limit for R/G/B LED channels | 330 Ω (adjust per LED Vf) | 3 |
| SW1–SW3 | Tactile push buttons | Navigation buttons | 6 × 6 mm THT or SMD | 3 |
| BZ1 | Buzzer | Optional (v3.1+) | 3–5 V passive piezo | 1 |

### RFID Reader (Optional)

| Ref | Component | Description | Interface | Qty |
|-----|-----------|-------------|-----------|-----|
| RFID1 | RFID reader module | Access control; 125 kHz or 13.56 MHz | UART / SPI (TBD) | 1 |

### Passive & Misc

| Ref | Component | Description | Value | Qty |
|-----|-----------|-------------|-------|-----|
| C_bulk | Bulk capacitor | 3.3 V rail decoupling | 100 µF, 10 V electrolytic | 2 |
| C_bypass | Bypass capacitors | IC decoupling | 100 nF, 50 V ceramic (X7R) | 10 |
| F1 | Fuse | MCU / low-voltage rail protection | 1 A, 250 V | 1 |

---

## SmartEVSE v4 (ESP32-S3 + CH32V203)

### Microcontrollers & Modules

| Ref | Component | Description | Package | Qty |
|-----|-----------|-------------|---------|-----|
| U1 | ESP32-S3 module | Xtensa dual-core 240 MHz, 802.11ac WiFi/BT, PSRAM | ESP32-S3-WROOM-1 (with PSRAM) | 1 |
| U2 | CH32V203C8T6 | WCH RISC-V 32-bit, 144 MHz; real-time analog/PWM coprocessor | LQFP-48 | 1 |

### Power Supply

| Ref | Component | Description | Spec | Qty |
|-----|-----------|-------------|------|-----|
| PSU1 | AC-DC converter module | 110–240 VAC → 3.3 V / 12 VDC | ≥ 1 A at 3.3 V | 1 |
| SSR1 | Solid State Relay | Main AC contactor; controlled by CH32V203 PB11 | 40 A, 240 VAC, 3–32 VDC control | 1 |
| SSR2 | Solid State Relay | Phase switching contactor; controlled by CH32V203 PB10 | 40 A, 240 VAC, 3–32 VDC control | 1 |

### HomePlug / V2G Modem

| Ref | Component | Description | Package | Qty |
|-----|-----------|-------------|---------|-----|
| U3 | QCA7000 | Qualcomm HomePlug GreenPHY modem; ISO 15118 SLAC; SPI to ESP32-S3 | QFN-48 | 1 |
| XTAL1 | Crystal | QCA7000 reference clock | 25 MHz | 1 |
| L_PLC1–2 | Inductors | PLC coupling / line filter | TBD | 2 |
| C_PLC1–4 | Capacitors | PLC coupling / AC blocking | TBD | 4 |

### Control Pilot (CP) Circuit

| Ref | Component | Description | Value / Spec | Qty |
|-----|-----------|-------------|--------------|-----|
| R_CP1 | Resistor | CP pilot series resistor (+ 12 V side) | 1 kΩ, 1% | 1 |
| R_CP2 | Resistor | CP pilot pull-down / state B | 2.74 kΩ, 1% | 1 |
| D_CP1 | Diode | CP pilot diode (IEC 61851-1) | 1N4148 or equivalent | 1 |

### Proximity Pilot (PP) Circuit

| Ref | Component | Description | Value | Qty |
|-----|-----------|-------------|-------|-----|
| R_PP1 | Resistor | PP sense pull-up | 470 Ω | 1 |

### Temperature Sensing

| Ref | Component | Description | Value | Qty |
|-----|-----------|-------------|-------|-----|
| RT1 | NTC Thermistor | PCB temperature monitoring; sampled by CH32V203 PA4 | 10 kΩ NTC, B = 3950 K | 1 |
| R_NTC1 | Resistor | NTC divider resistor | 10 kΩ | 1 |

### Residual Current Monitor (RCM)

| Ref | Component | Description | Spec | Qty |
|-----|-----------|-------------|------|-----|
| RCM1 | RCM module | Detects AC leakage > 6 mA DC; RCMTEST (CH32V203 PB6, active low), RCMFAULT (PB9) | e.g. RC-1A or equivalent | 1 |

### Zero-Cross Detector

| Ref | Component | Description | Spec | Qty |
|-----|-----------|-------------|------|-----|
| OPT2 | Optotriac | Mains zero-cross detection; CH32V203 PB8 hardware interrupt | MOC3021 or equivalent | 1 |
| R_ZC1 | Resistor | Current limit for optotriac LED | 4.7 kΩ, 0.5 W | 1 |

### RS485 / Modbus Interface

| Ref | Component | Description | Package | Qty |
|-----|-----------|-------------|---------|-----|
| U4 | RS485 transceiver | Half-duplex RS485; TX=CH32V203 PA2, RX=PA3, DIR=PB2 | MAX3485 / SN65HVD1780 or equivalent | 1 |
| R_RS1 | Resistor | RS485 line termination (optional, end-of-bus only) | 120 Ω | 1 |

### Ethernet (Built-in Option)

| Ref | Component | Description | Package | Qty |
|-----|-----------|-------------|---------|-----|
| U5 | CH390D | 10/100BASE-T Ethernet MAC/PHY; SPI interface | QFN-32 | 1 |
| XTAL2 | Crystal | CH390D reference clock | 25 MHz | 1 |
| J_ETH | RJ45 connector | Ethernet port with integrated magnetics | RJ45 + magnetics | 1 |

### Cable Lock Actuator

| Ref | Component | Description | Spec | Qty |
|-----|-----------|-------------|------|-----|
| M1 | Cable lock actuator | Solenoid or motor; ACTA=CH32V203 PB13, ACTB=PB12 | 12 V DC | 1 |
| D1 | Flyback diode | Protects driver from inductive kickback | 1N4004 or equivalent | 1 |

### User Interface

| Ref | Component | Description | Spec | Qty |
|-----|-----------|-------------|------|-----|
| LCD1 | Graphical LCD | 128 × 64 px, SPI (HSPI pins: SDA=GPIO38, SCK=GPIO39) | ST7735 or KS0108 compatible | 1 |
| LED1 | RGB LED | Status indicator; LEDR=CH32V203 PA6, LEDG=PA7, LEDB=PB0 (all PWM via TIM3) | 5 mm or SMD common-cathode RGB | 1 |
| R_R, R_G, R_B | Resistors | Current limit for R/G/B LED channels | 330 Ω (adjust per LED Vf) | 3 |
| SW1–SW3 | Tactile push buttons | Navigation; BUTTON1=ESP32-S3 GPIO0, BUTTON3=GPIO2, BUT_SW_IN=CH32V203 PB4 | 6 × 6 mm THT or SMD | 3 |
| BZ1 | Buzzer | Optional | 3–5 V passive piezo | 1 |

### Inter-MCU Link

| Ref | Component | Description | Spec | Qty |
|-----|-----------|-------------|------|-----|
| — | UART level shifter (if needed) | ESP32-S3 ↔ CH32V203 UART at 115,200 baud | 3.3 V ↔ 3.3 V (may not require level shift) | 1 |

### RFID Reader (Optional)

| Ref | Component | Description | Interface | Qty |
|-----|-----------|-------------|-----------|-----|
| RFID1 | RFID reader module | Access control | UART / SPI (TBD) | 1 |

### Passive & Misc

| Ref | Component | Description | Value | Qty |
|-----|-----------|-------------|-------|-----|
| C_bulk | Bulk capacitor | 3.3 V rail decoupling | 100 µF, 10 V electrolytic | 2 |
| C_bypass | Bypass capacitors | IC decoupling | 100 nF, 50 V ceramic (X7R) | 15 |
| F1 | Fuse | MCU / low-voltage rail protection | 1 A, 250 V | 1 |

---

## EtherLCD Add-on Board (v3.1+)

Adds 10/100 Ethernet to v3 hardware without removing the LCD or navigation buttons. Connects over SPI to the ESP32.

### ICs

| Ref | Component | Description | Package | Qty |
|-----|-----------|-------------|---------|-----|
| U1 | CH32V003 | WCH RISC-V, 48 MHz; muxes SPI between LCD and Ethernet, monitors buttons | SOP-20 / QFN-20 | 1 |
| U2 | CH390D | 10/100BASE-T Ethernet MAC/PHY; SPI interface | QFN-32 | 1 |

### Connectors & Interface

| Ref | Component | Description | Spec | Qty |
|-----|-----------|-------------|------|-----|
| J_ETH | RJ45 connector | Ethernet port with integrated magnetics | RJ45 + magnetics | 1 |
| J_SPI | Board-to-board connector | SPI bus + power from main ESP32 board | 2.54 mm pin header | 1 |

### Crystals

| Ref | Component | Description | Value | Qty |
|-----|-----------|-------------|-------|-----|
| XTAL1 | Crystal | CH390D PHY reference clock | 25 MHz | 1 |

### Passive & Misc

| Ref | Component | Description | Value | Qty |
|-----|-----------|-------------|-------|-----|
| C_bypass | Bypass capacitors | IC decoupling | 100 nF, 50 V ceramic (X7R) | 6 |
| C_bulk | Bulk capacitor | Local rail decoupling | 10 µF, 10 V electrolytic | 1 |
| R_pull | Pull-up/pull-down resistors | SPI CS / boot configuration | 10 kΩ | 2 |

---

## Notes

- All **TBD** values require verification against the schematic (not currently in this repository).
- Component part numbers and values for the CP pilot, PP, and RCM circuits depend on the exact analog front-end design; consult the original hardware schematics.
- RS485 termination resistor (120 Ω) is only fitted on the last device in an RS485 chain.
- SSR ratings should be selected based on the maximum local mains current and voltage; 40 A / 240 VAC is a typical safe choice for 32 A charging.
- The QCA7000 PLC coupling network (inductors, capacitors) values depend on the PCB layout and mains coupling method; refer to the QCA7000 reference design.
