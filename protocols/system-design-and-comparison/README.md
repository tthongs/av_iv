# Embedded Protocols: Speeds, Use Cases, PCB Design & Component Interfacing

Welcome to the **Cross-Protocol System Design & Comparison Knowledge Base**. This directory synthesizes the engineering specifications across **CAN, LIN, I2C, SPI, UART, and NFC** into a unified system-architecture, PCB layout, component selection, and hardware interfacing reference.

---

## 1. Master Protocol Benchmark Matrix

| Protocol | Speed / Bitrate Range | Max Distance | Physical Lines & Topology | Primary Use Cases |
| :--- | :--- | :--- | :--- | :--- |
| **CAN / CAN FD / XL** | 50 kbps – 1.0 Mbps (FD: 2–5+ Mbps; XL: 10–20+ Mbps) | 40 m @ 1 Mbps; 1 km @ 50 kbps | 2 differential (`CAN_H`, `CAN_L`), Multi-master broadcast | Powertrain, ADAS, EV BMS, heavy-duty J1939, industrial automation |
| **LIN** | 2.4 – 19.2 kbps (max 20 kbps) | 40 m | 1 single-wire (`V_BAT`) + GND, Single-master / up to 15 slaves | Automotive body mechatronics (doors, seats, mirrors, wipers, HVAC) |
| **I2C** | 100 kbps, 400 kbps, 1.0 Mbps, 3.4 Mbps, 5.0 Mbps (UFm) | < 2–3 m (buffered: 20–50 m) | 2 open-drain (`SDA`, `SCL`), Multi-master / multi-target | Board-level sensors, RTCs, EEPROMs, PMICs, display controllers |
| **SPI / QSPI / OSPI** | 1 – 50+ MHz (QSPI: 104–133 MHz; OSPI: 133–200 MHz) | < 30 cm | 4+ push-pull (`SCLK`, `MOSI`, `MISO`, `CS#`), Star or Daisy-chain | NOR/NAND Flash (XiP), IMUs, high-speed ADCs, TFT displays, NFC AFEs |
| **UART / RS-232 / RS-485** | 9.6 kbps – 1.5+ Mbps (TTL <= 10M; RS-232 <= 115.2k; RS-485 <= 10–50M) | TTL < 30 cm; RS-232 15 m; RS-422/485 1200 m | 2 (`TX`, `RX`) point-to-point or 2 (`A`, `B`) multi-drop | Debug consoles, GPS/cellular modems, Modbus RTU, DMX512 |
| **NFC (13.56 MHz)** | 106, 212, 424, 848 kbps (Type 5 / ISO 15693: 26.48 kbps) | <= 4–10 cm (Type 5 vicinity: up to 1 m) | Inductive H-field coil; Reader/Writer, Card Emulation, P2P | Contactless payment, access control, smart tags, IoT pairing, HCE |

---

## 2. Directory Roadmap

| Document | Primary Focus | Key Topics Covered |
| :--- | :--- | :--- |
| **[speeds-use-cases-and-examples.md](speeds-use-cases-and-examples.md)** | Speeds, Scenarios & Hardware Examples | Standardized bitrate modes, effective throughput, distance vs. speed limits, automotive/industrial/IoT use cases, and silicon examples |
| **[pcb-design-and-component-selection.md](pcb-design-and-component-selection.md)** | PCB Layout & Component Selection | Differential/single-ended impedance, trace length matching, crosstalk rules, pull-up/termination math, crystal/RC selection, TVS/CMC protection, and NFC ferrite shielding |
| **[component-interfacing-and-architectures.md](component-interfacing-and-architectures.md)** | Efficient Interfacing & System Patterns | Mixed-voltage translation (`VIO` vs `BSS138`), I2C multiplexers/extenders, SPI Star vs Daisy-Chain vs QSPI, SPI-to-NFC FIFO sizing, galvanic isolation, and CAN-to-LIN gateways |

---

## 3. Source Protocol Suites

- [CAN Protocol Suite](../can/README.md)
- [LIN Protocol Suite](../lin/README.md)
- [I2C Protocol Suite](../i2c/README.md)
- [SPI Protocol Suite](../spi/README.md)
- [UART Protocol Suite](../uart/README.md)
- [NFC Protocol Suite](../nfc/README.md)
