# VVDN Hardware Skill Interview Study Guide — `VVDN_SPPS_2026`

**Reference Design:** Smart Programmable Voltage Supply Module (`85–265 V AC In`, `5.0–20.0 V / 3.0 A DC Out`, `60.0 W Max`)  
**Project Artifacts:**  
- HDD: `HDD_task/VVDN_SPPS_2026_HDD_A0-01.docx`  
- Power Tree: `power_tree/VVDN_SPPS_2026_Power_Tree.xlsx`  
- Pin Mapping: `pin_mapping/VVDN_SPPS_2026_Pin_Mapping.xlsx`  
- Class-B Circuits: `pin_mapping/VVDN_SPPS_2026_Class_B_Circuits.xlsx`  

---

## 1. System Architecture Recap (30-Second Overview)

> *"Our power supply uses a two-stage isolated architecture (`AC -> +24.0 V DC -> 5.0–20.0 V DC`). First, universal AC mains (`85–265 V AC`) passes through fuse/NTC/EMI protection and a `GBU606` bridge rectifier into `+120–375 V DC` bulk. A fixed `65 kHz` `UC3842` flyback stage with a `PQ26/20` transformer steps this down across a `3000 V RMS` isolation barrier to a regulated `+24.0 V` bus via `MBR10100-M3` and `TL431` + optocoupler feedback. Finally, an `LM5176` 4-switch synchronous buck-boost (`4x SiRA58DP` MOSFETs) converts `+24.0 V` to `5.0–20.0 V / 3.0 A` on common secondary ground (`GND_SEC`), steered by an `STM32G474RET6` 12-bit DAC and monitored by an `INA226` (DC side) plus `AMC1311B-Q1 + TLV9001` and `Talema AC1005` CT (AC mains side)."*

---

## 2. Why Did We Select `STM32G474`? (Criteria & System Requirements)

### 2.1 Requirements That Drove the MCU Choice
1. **Precision Programmable Output (`5.0–20.0 V`) via Analog Summing (`PA4`):**
   - `LM5176` regulates its `FB` node to `0.800 V`. Injecting a clean DC voltage from an internal **12-bit buffered DAC (`DAC1_OUT1`)** into `FB` sweeps `5.0–20.0 V` (`~3.66 mV` theoretical step over `15 V / 4096`) in microseconds without PWM filter lag or ripple.
2. **Real-Time Non-Linear AC Mains Power Telemetry (`PA0`, `PA1`):**
   - Because the `GBU606` input bridge draws pulsed, non-sinusoidal AC current (`PF ≈ 0.55`), `V_RMS × I_RMS` only gives apparent power (`VA`). The MCU must sample `ADC_AC_VOLT` (`PA0`, `ADC12_IN1`) and `ADC_AC_CURR` (`PA1`, `ADC12_IN2`) at `1–10 kHz` and compute instantaneous active power $P_{AC} = \frac{1}{N}\sum v[k] \cdot i[k]$, true RMS values, and true `PF`.
   - Requires **fast dual 12-bit ADCs (`0.25 µs`)** plus a **hardware FPU / DSP engine**.
3. **Digital Monitoring, Fault Interrupts & Control (`I2C1`, GPIO, SWD):**
   - Needs `400 kHz` Fast-Mode I2C (`PA15/PB7`) to poll `INA226`, digital control/status for `LM5176_EN` (`PB0`), `LM5176_PGOOD` (`PB1`), `INA226_ALERT#` (`PC13`), and `SWD` debug (`PA13`, `PA14`, `PG10-NRST`).
4. **Minimal BOM & Clean Clocking:**
   - Runs on `+3.3 V` (`1.71–3.6 V` spec), `-40 to +85 °C`, with **`16 MHz ±1%` internal HSI + PLL (`170 MHz SYSCLK`)**, eliminating an external quartz crystal.

### 2.2 Why `STM32G474` Won Over Simpler MCUs (`STM32G0` / `STM32F0` / Arduino)
- **True Buffered DAC vs. Filtered PWM:** Filtered PWM requires an RC low-pass filter (`> 10 ms` settling delay) and still leaks residual switching ripple into the `0.800 V` feedback loop.
- **Cortex-M4F (`170 MHz`) + CORDIC/FMAC vs. Cortex-M0+:** Hardware FPU and dual simultaneous ADCs handle continuous RMS and $v\cdot i$ power math without stalling telemetry or fault checks.
- **Digital Power Headroom:** Includes **184 ps HRTIM**, **7 fast rail-to-rail comparators**, **USB FS**, and **UCPD**, enabling future firmware/revision upgrades (USB-C PD, SCPI UART on `PA2/PA3`, OLED/MicroSD logging) without changing the MCU platform.

---

## 3. Exact Variant Used: `STM32G474RET6` (`B` vs. `C` vs. `E`)

*(Source: [DS_stm32g474cb.pdf](file:///home/tthhongs/build_tthongs/av_iv/smart_programmable_power_supply/DataSheets/DS_stm32g474cb.pdf) Table 2 & Table 124 — covers the whole `STM32G474xB / xC / xE` family.)*

### 3.1 Part Number Breakdown (`STM32 G474 R E T 6`)
| Code | Selection | Family Options |
| :---: | :--- | :--- |
| **`R`** | **64 pins** (`LQFP-64`, `10 × 10 mm`) | `C`=48, **`R`=64**, `M`=80/81, `V`=100, `P`=121, `Q`=128 |
| **`E`** | **512 KB Flash** (Dual-Bank RWW) | `B`=128 KB, `C`=256 KB, **`E`=512 KB** |
| **`T`** | **LQFP package** | **`T`=LQFP**, `U`=UFQFPN, `H`=TFBGA, `I`=UFBGA, `Y`=WLCSP |
| **`6`** | **-40 to +85 °C** (`105 °C` Tj max) | **`6`=-40 to 85 °C**, `3`=-40 to 125 °C |

### 3.2 Hardware Comparison (`B` vs. `C` vs. `E` in `STM32G474Rx` 64-Pin)
Across `STM32G474RB` (`B`), `STM32G474RC` (`C`), and `STM32G474RE` (`E`):
- **CPU (`170 MHz`), SRAM (`128 KB`), GPIOs (`52`), ADCs (`26 ch`), DACs (`7 ch / 3 external`), HRTIM, CORDIC, FMAC, I2C (`4`), SPI (`3`), USART/UART (`3+2`), and LQFP-64 pinout are 100% IDENTICAL.**
- **Only Flash size differs:** `B = 128 KB`, `C = 256 KB`, `E = 512 KB` (`E` supports dual-bank `2 × 256 KB` Read-While-Write updates).

### 3.3 Why We Chose `RET6` (Key Interview Takeaway)
- **`R` (64-pin LQFP)** avoids 48-pin crowding (`C` has only 38 GPIOs and 0 standalone UARTs per Table 2) while staying compact (`10 × 10 mm`) with exposed gull-wing leads for easy lab probing/rework and clean `PA15/PB7` I2C routing away from `PB8-BOOT0`.
- **`E` (512 KB)** gives maximum firmware headroom for prototype/bring-up (DSP telemetry, FreeRTOS, SCPI, dual-bank OTA updates, matches `NUCLEO-G474RE`), while maintaining a **zero-PCB-change BOM cost-down path to `STM32G474RBT6` (`128 KB`)** in volume production if final firmware fits under `128 KB`.

---

## 4. What Is the OTP Area in `STM32G474`?

*(Source: [DS_stm32g474cb.pdf](file:///home/tthhongs/build_tthhongs/av_iv/smart_programmable_power_supply/DataSheets/DS_stm32g474cb.pdf), Section 3.4, Page 19)*

- **Definition:** **OTP = One-Time Programmable** non-volatile user data memory inside Flash.
- **Size & Structure:** **1 Kbyte (`1024` bytes)** organized as **128 double-words (`128 × 64-bit`)**.
- **Bank & ECC:** Located in **Flash Bank 1 only**, protected by hardware **ECC** (Single-Error Detection/Correction + Double-Error Detection).
- **Critical Rule:** **Cannot be erased** (even on mass Flash erase), and each 64-bit double-word can be **written once only**.
- **Project Use Cases (`VVDN_SPPS_2026`):**
  - Factory-programmed **board serial number & hardware rev (`Rev A0-01`)** that survive firmware updates.
  - Permanent **end-of-line analog calibration constants** (`DAC_VSET` slope/offset trim for `0.1%` resistors, `10 mΩ` shunt calibration, `AMC1311`/`AC1005` gain trim).
- **Interview Pitfall Note:** Never write temporary R&D test values into OTP during prototype bring-up—keep tunable calibration in main Flash until final production end-of-line programming. Distinguish OTP from **Option Bytes** (chip config) and **PCROP / Securable memory** (code/key IP protection).

---

## 5. Component-by-Component Selection Criteria, Advantages & Disadvantages (All Project ICs & Key Semiconductors)

| Part | Stage / Role | Key Datasheet Specs | Advantages Over Alternatives | Disadvantages / Trade-Offs & Mitigation |
| :--- | :--- | :--- | :--- | :--- |
| **`GBU606` / `GBU0606000L660`** | Stage 2 Bridge Rectifier (`GBU-4`) | `600 V` PIV, `6.0 A` IF (`375/600 = 62.5%` derating) | Compact single `GBU-4` inline package; handles cold-start surge cleanly; easier heatsinking than 2 A `KBP` or 4 discrete diodes | `~1.6–2.0 W` diode conduction drop (`2 × ~0.95 V`) vs. active MOSFET bridge (`TEA2208T`), which adds excessive cost/complexity at `75 W` |
| **`UC3842`** | Stage 3 Flyback PWM Ctrl (`SOIC-8`/`DIP-8`) | `65 kHz` fixed clock, `16 V ON / 10 V OFF` UVLO, `1.0 V` CS limit | `6 V` UVLO hysteresis prevents startup hiccup (vs. `UC3843`'s `0.8 V`); fixed `65 kHz` keeps EMI filter predictable; low-cost, multi-sourced | External HV startup resistors burn standby bias power; no built-in QR/burst light-load mode; duty must stay `≤ 45%` (`< 50%`) or add slope comp |
| **`NTB60N06`** | Stage 3 Primary Switch (`D2PAK`) | `60 V, 60 A, 14 mΩ` (BOM baseline part) | `D2PAK` (`TO-263`) provides low inductance and solid PCB copper heatsinking vs. `SO-8` | **Critical Spec Gap:** `60 V` rating works only for low-voltage DC bench test (`≤ 35 V`); live `265 V AC` mains (`~600 V` peak `V_DS`) requires a **`650–800 V` `D2PAK` drop-in** (`IPB80R290P7` / `STP10NK80Z`) |
| **`MBR10100-M3`** | Stage 3 Secondary Rectifier (`TO-220AC`) | `100 V` VRRM, `10 A` IF, `Vf ≤ 0.65 V @ 125 °C` (`Pin 1/Tab = Cathode`) | Zero reverse-recovery (`t_rr`) loss vs. PN fast diodes; eliminates sync-FET timing misfire/shoot-through complexity | `~1.8 W` loss at `3 A` requires small heatsink; `86.5 V / 100 V` (`86.5%`) stress at `265 V AC` is tight (`120–150 V` Schottky gives extra margin) |
| **`TL431` + Optocoupler** | Stage 3 `+24.0 V` Isolated Loop | `V_REF = 2.495 V`, `SOT-23-3` + `4-pin` iso (`≥ 3 kV RMS`) | Tight `±1%` regulation with `Type-II` loop gain vs. Zener (`±5%`) or PSR (`±5%`); low cost | Opto CTR ages with temp/time and limits loop BW (`< 5 kHz`) — mitigated by keeping `+24 V` fixed and regulating loads fast in Stage 4 |
| **`LM5176`** | Stage 4 Buck-Boost Ctrl (`HTSSOP-28`) | `4.2–55 V` IN, `0.800 V` FB ref, `300 kHz`, `CCM + Hiccup`, `CS/CSG` limit | Non-inverting common `GND_SEC`; `VIN` stress only `24 V` vs. `44 V` in SEPIC; pure 2-FET Buck (`5–18 V`) gives `> 95%` eff.; external FET scalability vs. `TPS55288` | Needs 4 external FETs + 2 `BOOT` caps + careful `HTSSOP-28` PowerPAD layout; low-side `CS/CSG` trip is fixed, relying on MCU/alert or optional `ISNS` for programmable CC |
| **`4x SiRA58DP`** | Stage 4 H-Bridge FETs (`PowerPAK SO-8`) | `40 V, 2.65 mΩ` max `R_DS(on)`, `Q_g = 23 nC`, `109 A` | `28 V / 40 V = 70%` safe derating; tiny `< 0.1 W` conduction loss eliminates Stage 4 heatsinks; low package inductance | Bottom-pad `PowerPAK SO-8` requires reflow/hot air (hard to hand-solder); higher `Q_g/C_oss` slightly increases light-load switching loss |
| **`AMC1311B-Q1`** | Stage 1 Isolated AC V Sense (`SOIC-8W`) | `5000 V RMS` UL1577, gain `1`, `0–2.0 V` in, **`VDD1 = 3.0–5.5 V`** | Tiny size + flat harmonic fidelity across `5 kV` barrier vs. bulky 50 Hz PT or drifting linear optos (`IL300`); **`B`-grade** runs directly on `3.3 V VDD1` | Requires isolated primary `+3V3_PRI_ISO` LDO from `N_aux`; differential output needs external `TLV9001`; unipolar input needs `+1.01 V` primary DC bias |
| **`TLV9001`** | Secondary Diff-to-SE Op-Amp (`5-pin`) | `1.8–5.5 V` rail-to-rail I/O, low offset | True `3.3 V` R2R operation (unlike `LM358`); cheaper and smaller than an instrumentation amp (`INA333`) for unity `1:1` conversion | Requires `0.1%` matched resistors (`R3–R6`) to preserve CMRR; `SOT-23-5` vs. `SC70-5` have different pinouts—verify exact MPN |
| **`Talema AC1005`** *(Sensor)* | AC Current Transformer (`1000:1`) | `3000 V RMS` isolation, `Np=1 : Ns=1000`, `330 Ω` burden (`0.330 V/A`) | Galvanic isolation + zero insertion loss vs. hot shunt; wide linearity and negligible self-heating vs. Hall ICs (`ACS712`) | AC-only (cannot measure DC); needs `+1.65 V` DC bias divider (`2x 10 kΩ + 10 µF`) for `0–3.3 V` STM32 ADC input |
| **`INA226`** | Output DC Power Monitor (`VSSOP-10`) | `16-bit`, `2.5 µV/LSB` shunt, `1.25 mV/LSB` bus (`36 V` max), `I2C + ALERT` | `4×` finer current precision (`0.25 mA/LSB` on `10 mΩ`) than `12-bit INA219` or MCU 12-bit ADC; built-in `V × I` multiplier + fast `ALERT#` | I2C polling (`~1 ms`) cannot catch sub-5 µs dead shorts—paired with `LM5176` cycle-by-cycle `CS/CSG` hardware protection |
| **`STM32G474RET6`** | Host MCU (`LQFP-64`) | `170 MHz M4F`, `512 KB` Flash, `128 KB` RAM, `3` ext DAC, `5` ADC, `1% HSI` | True 12-bit DAC avoids PWM filter ripple/lag; hardware FPU/ADCs handle AC $v\cdot i$ math; internal `1% HSI` saves crystal; easy `RBT6` cost-down | More capability (`HRTIM`, `UCPD`, `512 KB`) than minimum Rev A0-01 firmware needs—justified by prototype headroom and clean `0.800 V` DAC steering |

---

## 6. High-Yield Rapid-Fire Interview Questions & Model Answers

1. **Why two stages (`AC -> +24 V -> 5–20 V`) instead of a single variable flyback (`5–20 V`)?**
   - *Answer:* Over a `4:1` output swing (`5 V` to `20 V`), the flyback primary auxiliary winding (`V_aux`) drops `4×` along with `V_out`. If sized for `16 V` at `20 V` out, `V_aux` collapses to `~4 V` at `5 V` out—dropping below `UC3842`'s `10 V` UVLO-off threshold and causing endless brownout resets. Fixing the flyback at `+24.0 V` keeps `V_aux` rock-steady at `+14 V` while giving `LM5176` a clean `24 V` bus.
2. **Why `PA15` & `PB7` for `I2C1` instead of `PB8` & `PB9`?**
   - *Answer:* On `STM32G474` `LQFP-64`, Pin 61 is shared (`PB8-BOOT0`). Putting an `I2C` `4.7 kΩ` pull-up on `PB8` fights the `10 kΩ` `BOOT0` pull-down needed for reliable Main Flash boot. Mapping `I2C1_SCL` (`AF4`) to Pin 51 (`PA15`) and `I2C1_SDA` (`AF4`) to Pin 60 (`PB7`) eliminates that boot-pin conflict completely.
3. **Why is `AMC1311B-Q1` specifically called out over base `AMC1311-Q1`?**
   - *Answer:* Base `AMC1311-Q1` requires `VDD1 = 4.5–5.5 V`, whereas our primary sensing circuit runs at `+3.3 V` (`R_BIAS = 11.5 kΩ` to `+3.3 V`). **`AMC1311B-Q1`** supports **`VDD1 = 3.0–5.5 V`**, matching the `3.3 V` divider directly.
4. **Why does `MBR10100-M3` need special schematic care?**
   - *Answer:* Per [mbr10100_shottkey_diode.pdf](file:///home/tthhongs/build_tthongs/av_iv/smart_programmable_power_supply/DataSheets/mbr10100_shottkey_diode.pdf), **Pin 1 (and the metal case tab) is Cathode**, and **Pin 2 is Anode**—reversing them in footprint/symbol shorts `+24 V` switching pulses directly!
