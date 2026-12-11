# PCB Design & Component Selection Across Embedded Protocols

This engineering reference details the physical-layer PCB layout rules, impedance/capacitance budgets, passive sizing equations, clock/oscillator constraints, and protection component choices for **CAN, LIN, I2C, SPI, UART, and NFC**.

---

## 1. PCB Routing & Signal Integrity Rules

### 1.1 CAN / CAN FD Differential Layout
1. **Controlled Differential Impedance**: Route `CAN_H` and `CAN_L` as a tightly coupled differential pair with **Z_diff = 120 Ω ± 10%**.
2. **Length Matching**: Keep trace length skew between `CAN_H` and `CAN_L` **< 2.0 mm** to avoid converting differential signals into common-mode EMI radiation.
3. **Linear Trunk Topology**: Daisy-chain the trunk from end to end with **120 Ω split termination at the two extreme ends only**. Avoid star topologies at high bitrates; keep tap stubs **< 0.3 m** for 1 Mbps.
4. **Component Placement Priority (Connector -> Transceiver)**:
   1. Dual TVS diode (`PESD2CAN` / `NUP2105L`) right at the connector pins.
   2. Common-Mode Choke (`51–100 µH`, e.g., `TDK ACT45B-510-2P`).
   3. Split termination (`60.4 Ω + 60.4 Ω + 4.7 nF`) on the transceiver side of the choke.
   4. CAN transceiver IC.

### 1.2 I2C Trace Capacitance & Crosstalk Control
1. **Total Bus Capacitance Budget (`C_b`)**:
   ```text
   C_b = C_trace + Sum(C_pin) + C_cable <= 400 pF (Sm/Fm) or 550 pF (Fm+)
   ```
   - 4-layer FR4 PCB trace: **1.5–2.5 pF/inch (0.6–1.0 pF/cm)**
   - IC pin capacitance: **5–10 pF per device**
   - External ribbon/twisted-pair cable: **30–60 pF/meter**
2. **Preventing `SCL` -> `SDA` Crosstalk**: Never run `SDA` and `SCL` closely parallel over long runs. Maintain **>= 3W trace spacing** or place a **grounded guard trace** between `SCL` and `SDA` so fast `SCL` edges do not inject glitches that look like false START/STOP conditions.
3. **Series Damping (`R_s`)**: Place **22 Ω–100 Ω** series resistors close to MCU pins to damp falling-edge ringing and improve ESD tolerance.

### 1.3 SPI & QSPI Transmission-Line Layout
1. **Critical Trace Length**: When edge rise time `t_rise < 2 ns`, treat traces as transmission lines beyond:
   ```text
   l_crit = t_rise / (2 * t_prop_per_cm)   (FR4 t_prop ≈ 0.065 ns/cm -> ~7.7 cm for 1.0 ns)
   ```
2. **Source Series Damping Resistors**: Match driver output impedance (`R_driver ≈ 15–25 Ω`) to a **50 Ω ± 10%** PCB microstrip trace:
   ```text
   R_series = Z_0 - R_driver ≈ 50 Ω - 20 Ω = 30 Ω  (Standard: 22 Ω to 33 Ω)
   ```
   Place these adjacent to `SCLK`, `MOSI`, `CS#` on the controller and `MISO` on the peripheral.
3. **QSPI / OSPI Routing**:
   - Maintain **50 Ω ± 10%** single-ended impedance over a **continuous, unbroken GND reference plane** (never cross plane splits).
   - Length-match `QSPI_CLK` and `IO0–IO3` within **± 1.0 mm** (≈ 6 ps skew) for 104–133 MHz operation.

### 1.4 LIN Single-Wire Harness & Capacitance Rules
- Keep total lumped bus capacitance **C_bus <= 10.0 nF** (`C_master + Sum(C_slave) + L_cable * ~100 pF/m`).
- Master includes a **1.0 nF** EMC capacitor to GND; each slave limits local filtering to **220 pF** so passive pull-up rise times stay crisp at 19.2 kbps.

### 1.5 NFC 13.56 MHz Antenna & Metal-Proximity Layout
- **Quality Factor (`Q`) Trade-Off**: `BW = f_c / Q`. Excessive `Q` (> 40) attenuates the **848 kHz** load-modulation sidebands and causes 100% ASK pause ringing. Damp the coil via series `R_Q` resistors to **Q = 20–30** (106 kbps) or **Q = 10–15** (848 kbps).
- **Metal & Battery Shielding**: Nearby aluminum housings or LiPo cells induce eddy currents that drop `L_ant` by 30–50% and shift resonance to 17+ MHz. Insert a **sintered ferrite sheet** (`µ_r' >= 100–150`, `µ_r'' < 3–5`, e.g., `3M AB5000`, `Würth WE-FSFS`) between the coil and metal, and always **retune `C_series`/`C_parallel` in-situ** inside the final enclosure.

---

## 2. Component Selection Matrix

### 2.1 Clocks & Oscillators
| Protocol | Clock Requirement | Rationale & Practical Trap |
| :--- | :--- | :--- |
| **CAN 2.0 / CAN FD** | **Quartz crystal (±50 to ±100 ppm)** | Ceramic resonators (> ±0.5%) are marginal at 500 kbps and **prohibited for CAN FD**. |
| **LIN** | Master: **Quartz (±0.5%)**;<br>Slave: **Internal RC (±14%)** | Slaves re-lock every frame using the 5 falling edges of the `0x55` Synch Byte. |
| **UART** | **Total link error < ±2.0% to ±3.0%** | A 16 MHz integer BRG gives **-3.55% error** at 115,200 baud (fails). Use a **fractional BRG** (-0.08%) or an **11.0592 MHz / 18.432 MHz** crystal (0.00% error). |

### 2.2 Resistors, Capacitors & Protection Devices
| Subsystem | Selected Component & Value | Engineering Reason |
| :--- | :--- | :--- |
| **CAN Split Termination** | Two **60.4 Ω (1% metal film)** + **4.7 nF (50V)** | `R_diff = 120.8 Ω`; center tap forms a ~1.13 MHz common-mode low-pass filter to GND. |
| **CAN EMC & Surge** | **51–100 µH** CMC + **< 15 pF** Dual TVS (`PESD2CAN` / `NUP2105L`) | Up to 30 dB common-mode attenuation (10–100 MHz); low cap preserves 2–5 Mbps FD edges; ±30 kV ESD. |
| **LIN Termination** | Master: **1.0 kΩ (1%)** + `BAS21`/`1N4148` diode;<br>Slave: **30 kΩ internal only** | Diode blocks reverse current during 6 V cold crank; adding 1 kΩ on a slave overloads drivers. |
| **LIN Surge Protection** | TVS `PESD1LIN` or `CDSOT23-T24CAN` (`V_WM >= 24 V`) | Withstands ISO 7637-2 Pulse 1 (-150 V), Pulse 3a/3b (±150 V), and Pulse 5b load dump (+35–40 V). |
| **I2C Pull-Ups (`R_p`)** | `R_p(min) = (V_DD - 0.4) / I_OL` to `R_p(max) = t_r(max) / (0.8473 * C_b)` | Example (3.3V, 400 kHz, 180 pF): valid `967 Ω–1967 Ω` -> pick **1.5 kΩ or 1.8 kΩ** (general 3.3V sweet spot: **2.2–4.7 kΩ**). |
| **SPI `CS#` Pull-Up** | **10 kΩ** to `V_DD` | Prevents floating MCU reset pins from asserting spurious chip selects during boot. |
| **USB-C / UART Bridge** | `CC1/CC2` **5.1 kΩ** to GND; `TX/RX` **1 kΩ** series; `DTR#` **100 nF** cap | 5.1 kΩ advertises UFP sink; 1 kΩ blocks phantom powering; 100 nF enables bootloader auto-reset. |
| **RS-232 Transceiver** | `MAX3232`/`SP3232` with four **0.1 µF X7R** charge-pump caps | Generates internal `±2 * V_CC` bipolar rails from a single 3.3 V or 5.0 V supply. |
| **RS-485 Bus** | **120 Ω (1%)** end terminators + **560 Ω–1 kΩ** fail-safe bias + `SM712` TVS | Prevents idle-bus receiver chatter and clamps -7 V to +12 V industrial surges. |
| **NFC RF Filter & Match** | `L_0 = 470/560 nH` + `C_0 = 100–120 pF` (`f_EMC ≈ 20 MHz`); **C0G/NP0 (±1–2%, >= 50V)** caps | Standard X7R/X5R caps suffer DC-bias & thermal drift that detune 13.56 MHz resonance. |
