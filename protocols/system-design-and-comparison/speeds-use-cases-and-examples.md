# Protocol Speeds, Use-Case Scenarios & Real-World Examples

This guide consolidates all standardized speeds, effective throughput/distance limits, domain use cases, and hardware/protocol examples across **CAN, LIN, I2C, SPI, UART, and NFC**.

---

## 1. CAN (Controller Area Network)

### Speed Tiers & Distance Limits
| Standard / Rate | Arbitration / Data Bitrate | Max Payload | Max Trunk Length (`L_bus`) | Max Stub Length (`L_stub`) |
| :--- | :--- | :--- | :--- | :--- |
| **Classical CAN (50 kbps)** | 50 kbps | 8 Bytes | 1,000 m (1 km) | < 10.0 m |
| **Classical CAN (125 kbps)** | 125 kbps | 8 Bytes | 500 m | < 5.0 m |
| **Classical CAN (250 kbps)** | 250 kbps | 8 Bytes | 250 m | < 2.5 m |
| **Classical CAN (500 kbps)** | 500 kbps | 8 Bytes | 100 m | < 1.0 m |
| **Classical CAN (1 Mbps)** | 1.0 Mbps | 8 Bytes | 25 – 40 m | < 0.3 m |
| **CAN FD (ISO 11898-1:2015)** | Up to 1.0 Mbps / **2.0–5.0+ Mbps** | 64 Bytes | Depends on nominal arbitration & TDC | < 0.3 m |
| **CAN XL (CiA 610-1 / ISO)** | Up to 1.0 Mbps / **10.0–20.0+ Mbps** | 2,048 Bytes | High-speed backbone segments | Tightly controlled |

### Use-Case Scenarios & Examples
- **CAN 2.0A (11-bit ID)**: Industrial automation and body ECUs running **CANopen** (COB-ID, NMT, SDO/PDO, Heartbeat).
- **CAN 2.0B (29-bit ID)**: Heavy-duty trucks, buses, diesel generators, and marine engines running **SAE J1939** (PGN/SPN, BAM, RTS/CTS).
- **CAN FD**: Automotive **powertrain, ADAS, central gateways**, and high-speed **UDS (ISO 14229 / ISO 15765-2 DoCAN)** ECU diagnostics and firmware flashing.
- **CAN XL**: Software-Defined Vehicles (SDVs) and Automotive Ethernet bridging.
- **Silicon Examples**: `NXP TJA1051T/3` and `TI TCAN1042V` transceivers on STM32 `bxCAN`/`FDCAN` or NXP `S32K`; `TI ISO1042` / `ADI ADM3053` isolated transceivers in **400V/800V EV traction inverters and Battery Management Systems (BMS)**.

---

## 2. LIN (Local Interconnect Network)

### Speed Tiers & Timing Budgets
- **Maximum Standardized Bitrate**: **20.0 kbps** (strict EMC ceiling allowing unshielded single-wire harness up to **40 m**, max **16 nodes** = 1 Master + 15 Slaves).
- **Standard Industry Baud Rates**: **19,200 bps** (most common), **9,600 bps**, and **2,400 bps**.
- **Frame Timing @ 19,200 bps**:
  - 1-byte payload: **2.81 ms** nominal (**3.94 ms** max 1.4x slot -> ~253.9 fps)
  - 4-byte payload: **4.38 ms** nominal (**6.12 ms** max 1.4x slot -> ~163.3 fps)
  - 8-byte payload: **6.46 ms** nominal (**9.04 ms** max 1.4x slot -> ~110.6 fps; typically scheduled in a **10.0 ms** slot)

### Use-Case Scenarios & Examples
- **Cost-Effective Automotive Sub-Bus**: Replaces CAN beneath a Body Control Module (BCM) at **0.3x–0.5x the cost**, eliminating quartz crystals on slave nodes (slaves run on ±14% internal RC oscillators calibrated per frame via the `0x55` Synch Byte).
- **Applications**: Door lock actuators, left/right side mirrors, power seat modules, windshield wipers, rain/light sensors, and HVAC dampers/blowers.
- **Silicon Examples**: `NXP TJA1021`, `Microchip MCP2003A`, and `TI TLIN1029-Q1` single-wire 12V transceivers.

---

## 3. I2C (Inter-Integrated Circuit)

### Standardized Speed Modes (NXP UM10204)
| Mode Name | Acronym | Max Bit Rate | Directionality | Max Bus Capacitance (`C_b`) | Typical Applications |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Standard-mode** | **Sm** | **100 kbps** | Bidirectional | 400 pF | Legacy sensors, RTCs, basic EEPROMs |
| **Fast-mode** | **Fm** | **400 kbps** | Bidirectional | 400 pF | Modern MCUs, IMUs, environmental sensors |
| **Fast-mode Plus** | **Fm+** | **1.0 Mbps** | Bidirectional | 550 pF (`I_OL` = 20 mA) | LED drivers, high-speed DACs/ADCs, display controllers |
| **High-speed mode** | **Hs-mode** | **3.4 Mbps** | Bidirectional | 100 – 400 pF (active pull-up) | High-speed data loggers, secure elements, camera control |
| **Ultra Fast-mode** | **UFm** | **5.0 Mbps** | Unidirectional | 400 pF (push-pull) | High-speed LED array displays, digital signal routing |

- **Distance Range**: Typically **< 2–3 m** on-board/short harness; extendable via `P82B715`/`P82B96` buffers (up to **50 m**) or `PCA9615` differential I2C (**3 m @ 1 MHz**, **20+ m @ 100 kHz**).

### Examples
- **6-DOF IMU**: `MPU-6050` at 7-bit address `0x68` (random register read of `ACCEL_XOUT_H/L` at `0x3B`).
- **EEPROM & Environmental Sensors**: `Microchip 24LC256` EEPROM (`0x50`), `BMP280` pressure/temp sensor (`0x76`), and `TCA9548A` 8-channel I2C multiplexer (`0x70`) for multiple sensors sharing address `0x29`.

---

## 4. SPI (Serial Peripheral Interface)

### Speed Tiers & Effective 1 KB Burst Throughput (Distance < 30 cm)
| Variant | Data Lines | Typical Max Clock | Peak Bandwidth | Effective 1 KB Read Throughput |
| :--- | :--- | :--- | :--- | :--- |
| **Standard SPI** | 2 (`MOSI`, `MISO`) | 25 – 50 MHz (up to 80 MHz) | 3 – 6 MB/s (@ 25–50 MHz) | **1.20 MB/s** @ 10 MHz; **6.10 MB/s** @ 50 MHz; **9.75 MB/s** @ 80 MHz |
| **Dual SPI** | 2 (`IO0`, `IO1`) | 80 – 104 MHz | 20 – 26 MB/s | **11.9 MB/s** @ 50 MHz; **24.8 MB/s** @ 104 MHz |
| **Quad SPI (QSPI)** | 4 (`IO0–IO3`) | 104 – 133 MHz | 52 – 66 MB/s | **23.3 MB/s** @ 50 MHz; **48.9 MB/s** @ 104 MHz |
| **Octal SPI (OSPI)** | 8 (`IO0–IO7`) | 133 – 200 MHz (SDR/DTR) | 200 – 400 MB/s | High-density automotive flash & IoT PSRAM |

### Use-Case Scenarios & Examples
- **NOR Flash & Execute-in-Place (XiP)**: `Winbond W25Q128FV` / `W25Q128JV` (up to 133 MHz QSPI) and `Macronix MX25` series for Linux SoC boot and MCU XiP.
- **High-Rate Sensors & Precision ADCs**: `Bosch BMI088` IMU, `TI ADS1118` ADC, and arbitrary bit-length ADCs (`Microchip MCP3008` 10-bit 24-clock transfer, `TI ADS7886`, `ADI AD7928`).
- **Cascaded Outputs**: `MAX7219` LED matrix drivers, `TLC5940`, and `74HC595` shift registers in daisy-chain topology.

---

## 5. UART (Universal Asynchronous Receiver-Transmitter)

### Baud Rates & Physical Layer Standards
- **Common `8-N-1` Baud Rates** (80% efficiency = `Baud / 10` Bytes/s):
  - **9,600 baud**: 960 B/s
  - **19,200 baud**: 1,920 B/s
  - **38,400 baud**: 3,840 B/s
  - **57,600 baud**: 5,760 B/s
  - **115,200 baud**: 11,520 B/s (debug console default)
  - **921,600 baud**: 92,160 B/s (90.0 KB/s)
  - **1,500,000 baud (1.5M)**: 150,000 B/s (146.5 KB/s)

| Physical Standard | Signaling | Max Distance | Max Data Rate | Topology / Duplex |
| :--- | :--- | :--- | :--- | :--- |
| **TTL / CMOS** | Single-ended (0–3.3V/5V) | < 30 cm | Up to 10 Mbps | Point-to-point, Full-duplex |
| **RS-232** | Bipolar (±3V to ±15V) | 15 m | 115.2 kbps | Point-to-point, Full-duplex |
| **RS-422** | Differential | 1,200 m | 10 Mbps | Multi-drop (1 Tx, 10 Rx) |
| **RS-485** | Differential (`A`, `B`) | 1,200 m | 10 – 50 Mbps | Multi-point (32 loads), Half-duplex |

### Use-Case Scenarios & Examples
- **Board Debug & Modems**: Linux serial consoles (`/dev/ttyS*`), GPS modules, `SIM800L` cellular modems, and USB-to-UART bridges (`FT232RL`, `CP2102N`, `CH340N`).
- **Legacy Instruments**: `MAX3232` / `SP3232` RS-232 transceivers for PC COM ports and test gear.
- **Industrial & Stage Control**: `MAX485` / `SN65HVD72` RS-485 transceivers for **Modbus RTU** factory networks; **DMX512** stage lighting (88 µs BREAK before 512-byte universe frames).

---

## 6. NFC (Near Field Communication)

### Over-the-Air & Host Interface Speeds
- **Carrier Frequency**: **13.56 MHz** inductive magnetic coupling (H-field, **1.5–7.5 A/m**); range **<= 4–10 cm** (up to **1 m** for ISO 15693 / Type 5 vicinity cards).
- **RF Data Rates by NFC Forum Tag Type**:
  - **Type 1** (ISO 14443A, `Innovision Topaz`): **106 kbps** (96 B – 2 KB)
  - **Type 2** (ISO 14443A, `NXP NTAG213/215/216`, `MIFARE Ultralight`): **106 kbps** (48 B – 2 KB)
  - **Type 3** (JIS X 6319-4, `Sony FeliCa Lite-S`): **212 / 424 kbps** (up to 1 MB)
  - **Type 4** (ISO 14443-4 T=CL, `NXP DESFire`, `Smart MX`): **106, 212, 424, 848 kbps** (up to 32 KB; AES/3DES/ECC + HCE)
  - **Type 5** (ISO/IEC 15693, `NXP ICODE SLIX`, `ST25TV`): **26.48 kbps** (64 B – 8 KB, up to 1 m)
- **Host-to-Transceiver SPI Clock**: **5 MHz** (`PN532`), **10 MHz** (`MFRC522`, `TRF7970A`), **10–20 MHz** (`ST25R3916`).

### Use-Case Scenarios & Examples
- **Reader/Writer**: Smart posters, NDEF URL/Wi-Fi/BLE IoT pairing (`NTAG21x`).
- **Card Emulation / HCE**: EMV contactless payments, transit cards, and door access control (`ST25R3916` up to 1.6 W RF output; `MFRC522` for low-cost access control).
- **Peer-to-Peer (P2P)**: Bidirectional device exchange using ISO/IEC 18092 (LLCP / SNEP) with `PN532`.
