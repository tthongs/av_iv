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

*(Source: [DS_stm32g474cb.pdf](file:///home/tthhongs/build_tthongs/av_iv/smart_programmable_power_supply/DataSheets/DS_stm32g474cb.pdf), Section 3.4, Page 19)*

- **Definition:** **OTP = One-Time Programmable** non-volatile user data memory inside Flash.
- **Size & Structure:** **1 Kbyte (`1024` bytes)** organized as **128 double-words (`128 × 64-bit`)**.
- **Bank & ECC:** Located in **Flash Bank 1 only**, protected by hardware **ECC** (Single-Error Detection/Correction + Double-Error Detection).
- **Critical Rule:** **Cannot be erased** (even on mass Flash erase), and each 64-bit double-word can be **written once only**.
- **Project Use Cases (`VVDN_SPPS_2026`):**
  - Factory-programmed **board serial number & hardware rev (`Rev A0-01`)** that survive firmware updates.
  - Permanent **end-of-line analog calibration constants** (`DAC_VSET` slope/offset trim for `0.1%` resistors, `10 mΩ` shunt calibration, `AMC1311`/`AC1005` gain trim).
- **Interview Pitfall Note:** Never write temporary R&D test values into OTP during prototype bring-up—keep tunable calibration in main Flash until final production end-of-line programming. Distinguish OTP from **Option Bytes** (chip config) and **PCROP / Securable memory** (code/key IP protection).

---

## 5. Component-by-Component Characteristics, Advantages & Disadvantages

### 5.1 Quick Summary Matrix

| Part | Stage / Role | Key Datasheet Specs | Advantages Over Alternatives | Disadvantages / Trade-Offs & Mitigation |
| :--- | :--- | :--- | :--- | :--- |
| **`STM32G474RET6`** | Host MCU (`LQFP-64`) | `170 MHz M4F`, `512 KB` Flash, `128 KB` RAM, `3` ext DAC, `5` ADC, `1% HSI` | True 12-bit DAC avoids PWM filter ripple/lag; hardware FPU/ADCs handle AC $v\cdot i$ math; internal `1% HSI` saves crystal; easy `RBT6` cost-down | More capability (`HRTIM`, `UCPD`, `512 KB`) than minimum Rev A0-01 firmware needs—justified by prototype headroom and clean `0.800 V` DAC steering |
| **`GBU606` / `GBU0606000L660`** | Stage 2 Bridge Rectifier (`GBU-4`) | `600 V` PIV, `6.0 A` IF (`375/600 = 62.5%` derating) | Compact single `GBU-4` inline package; handles cold-start surge cleanly; easier heatsinking than 2 A `KBP` or 4 discrete diodes | `~1.6–2.0 W` diode conduction drop (`2 × ~0.95 V`) vs. active MOSFET bridge (`TEA2208T`), which adds excessive cost/complexity at `75 W` |
| **`UC3842`** | Stage 3 Flyback PWM Ctrl (`SOIC-8`/`DIP-8`) | `65 kHz` fixed clock, `16 V ON / 10 V OFF` UVLO, `1.0 V` CS limit | `6 V` UVLO hysteresis prevents startup hiccup (vs. `UC3843`'s `0.6 V`); fixed `65 kHz` keeps EMI filter predictable; low-cost, multi-sourced | External HV startup resistors burn standby bias power; no built-in QR/burst light-load mode; duty must stay `≤ 45%` (`< 50%`) or add slope comp |
| **`NTB60N06`** | Stage 3 Primary Switch (`D2PAK`) | `60 V, 60 A, 14 mΩ` (BOM baseline part) | `D2PAK` (`TO-263`) provides low inductance and strong PCB copper heatsinking vs. `SO-8` | **Critical Spec Gap:** `60 V` rating works only for low-voltage DC bench test (`≤ 35 V`); live `265 V AC` mains (`~600 V` peak `V_DS`) requires a **`650–800 V` `D2PAK` drop-in** (`IPB80R290P7` / `STP10NK80Z`) |
| **`PQ26/20` (`3C95`)** | Stage 3 Isolation Transformer | `Ae = 121 mm²`, `Ve = 5470 mm³`, `le = 45.0 mm`, `220 µH` pri | Low core loss in `3C95` ferrite; high window area fits Triple-Insulated Wire (TIW) for `3 kV RMS` creepage/isolation | Larger height/footprint than planar magnetics; custom winding (`Pri / Aux / Sec`) requires strict dot polarity & leakage inductance control |
| **`MBR10100-M3`** | Stage 3 Secondary Rectifier (`TO-220AC`) | `100 V` VRRM, `10 A` IF, `Vf ≤ 0.65 V @ 125 °C` (`Pin 1/Tab = Cathode`) | Trench MOS Barrier Schottky (`TMBS®`): zero `t_rr` ringing vs. PN fast diodes; eliminates sync-FET timing misfire/shoot-through complexity | `~1.8 W` loss at `3 A` requires small heatsink; `86.5 V / 100 V` (`86.5%`) stress at `265 V AC` is tight (`120–150 V` Schottky gives extra margin) |
| **`TL431` + Optocoupler** | Stage 3 `+24.0 V` Isolated Loop | `V_REF = 2.495 V` (`0.2 Ω` Zout), `SOT-23-3` + `4-pin` iso (`≥ 3 kV RMS`) | Tight `±1%` regulation with `Type-II` loop gain vs. Zener (`±5%`) or PSR (`±5%`); low cost | Opto CTR ages with temp/time and caps loop BW (`< 5 kHz`) — mitigated by keeping `+24 V` fixed and regulating loads fast in Stage 4 |
| **`LM5176`** | Stage 4 Buck-Boost Ctrl (`HTSSOP-28`) | `4.2–55 V` IN, `0.800 V` FB ref, `300 kHz`, `CCM + Hiccup`, `CS/CSG` limit | Non-inverting common `GND_SEC`; `VIN` stress only `24 V` vs. `44 V` in SEPIC; pure 2-FET Buck (`5–18 V`) gives `> 95%` eff.; external FET scalability vs. `TPS55288` | Needs 4 external FETs + 2 `BOOT` caps + careful `HTSSOP-28` PowerPAD layout; low-side `CS/CSG` trip is fixed, relying on MCU/alert or optional `ISNS` for programmable CC |
| **`4x SiRA58DP`** | Stage 4 H-Bridge FETs (`PowerPAK SO-8`) | `40 V, 2.65 mΩ` max `R_DS(on)`, `Q_g = 23 nC`, `Qgd/Qgs < 1`, `109 A` | `28 V / 40 V = 70%` safe derating; `< 0.1 W` conduction loss eliminates Stage 4 heatsinks; `Qgd/Qgs < 1` resists Miller shoot-through | Bottom-pad `PowerPAK SO-8` requires reflow/hot air (hard to hand-solder); higher `Q_g/C_oss` slightly increases light-load switching loss |
| **`AMC1311B-Q1`** | Stage 1 Isolated AC V Sense (`SOIC-8W`) | `5000 V RMS` UL1577 (`1500 V` work), gain `1`, `0–2.0 V` in, **`VDD1 = 3.0–5.5 V`** | Capacitive `SiO2` barrier resists magnetic EMI vs. bulky 50 Hz PT or drifting linear optos (`IL300`); **`B`-grade** runs directly on `3.3 V VDD1` | Requires isolated primary `+3V3_PRI_ISO` LDO from `N_aux`; differential output needs external `TLV9001`; unipolar input needs `+1.01 V` hot bias |
| **`TLV9001`** | Secondary Diff-to-SE Op-Amp (`5-pin`) | `1.8–5.5 V` rail-to-rail I/O, low offset | True `3.3 V` R2R operation (unlike `LM358`); cheaper and smaller than an instrumentation amp (`INA333`) for unity `1:1` conversion | CMRR depends strictly on `0.1%` resistor matching (`R3–R6`); `SOT-23-5` vs. `SC70-5` have different pinouts—verify exact MPN |
| **`Talema AC1005`** *(Sensor)* | AC Current Transformer (`1000:1`) | `3000 V RMS` isolation, `Np=1 : Ns=1000`, `330 Ω` burden (`0.330 V/A`) | Galvanic isolation + zero insertion loss vs. hot shunt; wide linearity and negligible self-heating vs. Hall ICs (`ACS712`) | AC-only (cannot measure DC); needs `+1.65 V` DC bias divider (`2x 10 kΩ + 10 µF`) for `0–3.3 V` STM32 ADC input |
| **`INA226`** | Output DC Power Monitor (`VSSOP-10`) | `16-bit`, `2.5 µV/LSB` shunt, `1.25 mV/LSB` bus (`36 V` max), `I2C + ALERT` | `4×` finer current precision (`0.25 mA/LSB` on `10 mΩ`) than `12-bit INA219` or MCU 12-bit ADC; hardware `V × I` multiplier + fast `ALERT#` | I2C polling (`~1 ms`) cannot catch sub-5 µs dead shorts—paired with `LM5176` cycle-by-cycle `CS/CSG` hardware protection |

---

### 5.2 Detailed Component Profiles (For Thorough Reading)

#### 1. `STM32G474RET6` — Mixed-Signal Microcontroller (`LQFP-64`)
- **Selection Criteria & Role:** Secondary-side supervisory controller steering `LM5176` output (`5.0–20.0 V`) via DAC, sampling primary AC mains voltage/current (`PA0/PA1`) for true active power/PF calculation, and polling `INA226` over I2C.
- **Characteristics:** `32-bit Arm Cortex-M4 + FPU` (`170 MHz`, `213 DMIPS`), `512 KB` dual-bank ECC Flash (including `1 KB` Bank-1 OTP), `128 KB` SRAM, `5× 12-bit ADCs` (`0.25 µs` conversion, oversampling to 16-bit), `3× external buffered 12-bit DACs` (`1 MSPS`), `CORDIC` & `FMAC` math accelerators, `16 MHz ±1%` internal HSI, `1.71–3.6 V` (`+3.3 V` operated), `-40 to +85 °C`.
- **Advantages Over Alternatives:** Built-in buffered DAC (`PA4`) eliminates PWM RC filter settling delay (`>10 ms`) and ripple injection; FPU + dual ADCs compute non-sinusoidal AC $v\cdot i$ power continuously without CPU stalls; internal `±1%` oscillator eliminates an external crystal; `RB/RC/RE` variants are 100% pin-compatible for zero-rework cost-down.
- **Disadvantages & Mitigations:** Higher capability (`HRTIM`, `UCPD`, `512 KB`) than minimal Rev A0-01 firmware requires—justified by prototype flexibility and future UART SCPI (`PA2/PA3`) or USB-C PD upgrades. Pin 61 shares `PB8-BOOT0`, so `I2C1` is mapped cleanly to `PA15/PB7` instead of `PB8/PB9` to avoid boot pull-up contention.

#### 2. `GBU606` / `GBU0606000L660` — Glass-Passivated Bridge Rectifier (`GBU-4`)
- **Selection Criteria & Role:** Converts filtered universal mains (`85–265 V AC`, peak `375 V`) into raw HV DC (`+V_BULK`).
- **Characteristics:** Single-phase full-wave silicon rectifier (`600 V` max reverse voltage, `6.0 A` max average rectified current, `-55 to +150 °C` operating temperature, glass-passivated junctions, chamfered Pin 1 `+`).
- **Advantages Over Alternatives:** `375 V / 600 V = 62.5%` derating comfortably clears the `75%` rule; far higher surge robustness and heatsink mounting capability than `2 A` `KBP` bridges; cleaner PCB creepage and lower assembly time than 4 discrete diodes.
- **Disadvantages & Mitigations:** Two series diodes drop `~1.8–2.0 V` (`~1.6–2.0 W` heat at full load) compared to active MOSFET bridges (`TEA2208T`), which are unnecessarily costly at `75 W`. Also draws pulsed peak currents (`PF ≈ 0.55`), handled via `LCM1/2` EMI filtering and RMS-rated `CBULK1`.

#### 3. `UC3842` — Current-Mode Flyback PWM Controller (`SOIC-8` / `DIP-8`)
- **Selection Criteria & Role:** Primary-side isolated Flyback controller regulating the fixed `+24.0 V` intermediate rail at a constant `65 kHz` clock.
- **Characteristics:** Fixed-frequency peak current-mode control (`RT = 12.0 kΩ`, `CT = 2.2 nF`), **`16 V` UVLO turn-ON / `10 V` UVLO turn-OFF (`6 V` hysteresis)**, up to **`100%` duty-cycle capability**, `+5.0 V` trimmed `VREF`, `1.0 V` peak `CURRENT SENSE` comparator, high-current totem-pole gate output.
- **Advantages Over Alternatives:** Wide `6 V` UVLO hysteresis prevents startup hiccup cycling while `N_aux` rises (unlike `UC3843`/`UC3845` with `8.5 V / 7.9 V` = `0.6 V` hysteresis); fixed `65 kHz` frequency keeps EMI filter poles predictable vs. variable-frequency QR controllers; multi-sourced and easy to probe in lab bring-up.
- **Disadvantages & Mitigations:** Needs external HV startup resistors from `+V_BULK` (`~0.3–0.5 W` continuous bleed) and lacks ultra-low standby burst modes of modern controllers (`UCC28740`). Duty cycles `> 50%` in current mode require slope compensation—our turns ratio caps normal max duty at `~45%` (`85 V AC` low line), or `UC3844` adds an internal `50%` max clamp.

#### 4. `NTB60N06` — Flyback Primary Power MOSFET (`D2PAK` / `TO-263`)
- **Selection Criteria & Role:** Primary-side Flyback switching MOSFET (`Pin 1 = Gate`, `Pin 2/4 Tab = Drain`, `Pin 3 = Source`).
- **Characteristics:** N-channel power MOSFET in surface-mount `D2PAK`, rated **`60 V` VDS, `60 A` ID, `14 mΩ` RDS(on)**.
- **Advantages Over Alternatives:** `D2PAK` offers low package inductance and superior copper-pour heatsinking on SMD PCBs compared to smaller `SO-8` MOSFETs without through-hole `TO-220` clips.
- **Disadvantages & Mitigations:** **Critical Spec Gap:** `NTB60N06` is the specified Class-A BOM baseline (`60 V`), which is strictly limited to low-voltage DC bench tests (`≤ 35 V` bus). Full `85–265 V AC` operation (`+375 V DC` bulk + `144 V` reflected + leakage spike `≈ 600 V`) **must use a pin-compatible `650–800 V` `D2PAK` FET** (`IPB80R290P7` / `STP10NK80Z`) on the exact same footprint.

#### 5. `PQ26/20` (`3C95` Ferrite) — Isolated Flyback Transformer
- **Selection Criteria & Role:** Steps `+120–375 V DC` bulk down to `+24.0 V` (`60–72 W`) across a reinforced `3000 V RMS` isolation barrier.
- **Characteristics:** Ferroxcube `PQ26/20` core in `3C95` ferrite (`Ae = 121 mm²`, `Ve = 5470 mm³`, `le = 45.0 mm`), `220 µH` primary inductance, 3 windings: Primary, Auxiliary (`N_aux -> +14 V`), Secondary (`+24 V` Triple-Insulated Wire `TIW`).
- **Advantages Over Alternatives:** Compact `PQ` geometry provides excellent core shielding (lower EMI than open `EE` cores) and generous window area for TIW creepage; fixing secondary at `+24.0 V` keeps `N_aux` rock-steady at `+14 V` across the full `5–20 V` output span.
- **Disadvantages & Mitigations:** Custom 3-winding magnetics increase procurement lead time vs. standard inductors and require strict dot polarity & leakage control (`~2%` of `L_p`), mitigated by interleaved winding and an `RCD` clamp snubber (`D_SNUB US1M`, `22.6 kΩ`, `1 nF / 1 kV`).

#### 6. `MBR10100-M3` — Secondary Trench Schottky Rectifier (`TO-220AC`)
- **Selection Criteria & Role:** Rectifies `+24.0 V` secondary flyback pulses (`24 V`, `~3 A` average).
- **Characteristics:** Vishay **TMBS® (Trench MOS Barrier Schottky)** rated **`100 V` VRRM, `10 A` average IF**, `Vf ≤ 0.65 V @ 10 A / 125 °C`, `-65 to +150 °C`. **Pinout check:** `Pin 1 & Case Tab = Cathode`, `Pin 2 = Anode`.
- **Advantages Over Alternatives:** Eliminates reverse-recovery (`t_rr`) snap-off ringing and EMI seen in PN diodes; lowers `Vf` vs. planar Schottkys; avoids synchronous rectifier controller cost and cross-conduction timing misfire risks.
- **Disadvantages & Mitigations:** Dissipates `~1.8 W` at `3 A` average (`~0.6 V × 3 A`), needing a compact clip-on `TO-220` heatsink. At `265 V AC` high line, peak reverse voltage (`24 + 375/6 = 86.5 V`) hits `86.5%` of `100 V`—tighter than `75%` derating (keeping spikes clamped or stepping up to `120–150 V` Schottky adds margin).

#### 7. `TL431` (`SOT-23-3`) + Optocoupler (`SMD-4`/`DIP-4`) — Isolated Feedback Loop
- **Selection Criteria & Role:** Regulates fixed `+24.00 V` bus accurately across the `3000 V RMS` primary/secondary safety barrier.
- **Characteristics:** `TL431` (`Pin 1=CATHODE`, `Pin 2=REF = 2.495 V`, `Pin 3=ANODE`) acts as a programmable shunt regulator/error amplifier (`~0.2 Ω` dynamic output impedance, up to `36 V` cathode) fed by `43.0 kΩ / 4.99 kΩ (0.1%)` resistors and driving the optocoupler LED into `UC3842 COMP`.
- **Advantages Over Alternatives:** Sharp turn-on knee and high open-loop gain give tight `±1%` regulation (far better than `±5%` Zener + opto or Primary-Side Regulation `PSR`); supports `Type-II` loop compensation directly between `CATHODE` and `REF`.
- **Disadvantages & Mitigations:** Needs `≥ 1 mA` minimum cathode bias (ensured by parallel `1.0 kΩ` resistor across opto LED); opto `CTR` drifts with age/temperature and caps loop bandwidth (`< 5 kHz`)—harmless here because `+24.0 V` is fixed while Stage 4 handles fast load transients locally.

#### 8. `LM5176` — 4-Switch Synchronous Buck-Boost Controller (`HTSSOP-28`)
- **Selection Criteria & Role:** Regulates fixed `+24.0 V` bus into programmable `5.0–20.0 V / 3.0 A` DC output on common `GND_SEC`.
- **Characteristics:** `4.2–55 V` VIN range, precision `0.800 V` `FB` ref, `300.0 kHz` fixed clock (`RT = 27.4 kΩ`), `MODE = 93.1 kΩ` (CCM + Hiccup OCP), integrated buck (`HDRV1/LDRV1`) & boost (`HDRV2/LDRV2`) drivers with `BOOT1/2`, `EN/UVLO`, `PGOOD`, low-side `CS/CSG` limit, exposed thermal `PowerPAD`.
- **Advantages Over Alternatives:** Delivers non-inverting positive common ground; switches only experience `24 V` stress (vs. `VIN + VOUT = 44 V` in SEPIC); automatically operates as a **pure 2-FET synchronous Buck** (`QC` ON, `QD` OFF) across `5–18 V` (`> 95%` peak efficiency) before seamless 4-switch transition near `20 V`; `0.800 V FB` accepts clean STM32 DAC steering (`51.1 kΩ / 2.61 kΩ / 11.0 kΩ`).
- **Disadvantages & Mitigations:** Requires 4 external FETs, bootstrap caps, compensation/timing networks, and careful `PowerPAD` PGND/AGND layout vs. monolithic QFN regulators (`TPS55288`). Low-side `CS/CSG` trip (`12 mΩ`) is hardware-fixed, so fine programmable CC thresholds rely on `INA226 ALERT# -> STM32` (or optional `ISNS`).

#### 9. `4× SiRA58DP` — TrenchFET® Gen IV N-MOSFETs (`PowerPAK SO-8`)
- **Selection Criteria & Role:** Forms the 4-switch H-bridge (`QA, QB, QC, QD`) around main inductor `L1` (`10.0 µH`).
- **Characteristics:** Vishay `40 V` VDS, `2.65 mΩ` max `R_DS(on) @ 10 V`, `Q_g = 23 nC`, **`Qgd / Qgs < 1`**, `100% Rg & UIS tested`, `109 A` continuous (`Pins 1–3=Source, 4=Gate, 5–8=Drain`).
- **Advantages Over Alternatives:** `28 V / 40 V = 70%` safe derating; ultra-low `2.65 mΩ` cuts total H-bridge conduction heat below `0.1 W` at `3 A` (zero heatsinks); `Qgd/Qgs < 1` prevents `dv/dt` Miller false turn-on shoot-through without slowing switching transitions.
- **Disadvantages & Mitigations:** Leadless bottom-pad `PowerPAK SO-8` requires reflow/hot-air assembly (difficult to hand-solder with an iron); higher `C_oss/Q_g` vs. lower-current FETs adds slight light-load gate-drive loss at `300 kHz`.

#### 10. `AMC1311B-Q1` (`AMC1311-Q1`) — Reinforced Isolated Amplifier (`SOIC-8 Wide`)
- **Selection Criteria & Role:** Senses raw AC mains voltage (`±375 V` peak) across the safety boundary for real-time `V_RMS` and `P_AC` computation.
- **Characteristics:** Capacitive `SiO2` isolation certified to `5000 V RMS` (UL1577 / IEC 60747-17, `1500 V RMS` working voltage), `0–2.0 V` high-impedance unipolar input, fixed gain `= 1`, AEC-Q100 (`-40 to +125 °C`). **`AMC1311B-Q1`** supports **`VDD1 = 3.0–5.5 V`**.
- **Advantages Over Alternatives:** Capacitive barrier is immune to stray magnetic interference from `PQ26/20`/`L1`; far smaller and flatter across line harmonics than bulky 50/60 Hz voltage transformers or aging linear optocouplers (`IL300`); `B`-grade runs directly on `+3.3 V VDD1` (no `5 V` primary regulator needed).
- **Disadvantages & Mitigations:** Requires isolated primary `+3V3_PRI_ISO` supply (`N_aux` + LDO); unipolar `0–2.0 V` input needs `+1.01 V` DC midpoint bias on the hot side (`11.5 kΩ / 5.1 kΩ`); differential output (`VOUTP/VOUTN`) needs `TLV9001` before `STM32 PA0`.

#### 11. `TLV9001` — Differential-to-Single-Ended Op-Amp (`5-Pin`)
- **Selection Criteria & Role:** Converts `AMC1311` differential output (`VOUTP - VOUTN`) to a clean single-ended `0.37–1.66 V` signal for `STM32 PA0`.
- **Characteristics:** Single-channel CMOS op-amp, `1.8–5.5 V` supply, rail-to-rail input and output swing, low offset, tiny 5-pin footprint (`SOT-23-5` or `SC70-5`).
- **Advantages Over Alternatives:** Full rail-to-rail swing at `+3.3 V` (unlike `LM358`, which clips around `1.8 V`); far cheaper and smaller than an integrated instrumentation amp (`INA333`) for unity `1:1` differential conversion.
- **Disadvantages & Mitigations:** CMRR depends strictly on `0.1%` matching of the four bridge resistors (`R3–R6 = 10.0 kΩ`); **`SOT-23-5` vs. `SC70-5` packages use different pin numbers**—verify exact MPN before PCB layout.

#### 12. `Talema AC1005` — Toroidal AC Current Transformer (`1000:1`)
- **Selection Criteria & Role:** Isolates and senses AC mains Line current (`I_AC(t)`) for true active power and `I_RMS` telemetry.
- **Characteristics:** `Np = 1` wire pass-through aperture, `Ns = 1000` secondary, `3000 V RMS` isolation, `R_burden = 330 Ω` (`0.330 V/A`) biased around `+1.65 V` (`2x 10 kΩ + 10 µF`) into `STM32 PA1`.
- **Advantages Over Alternatives:** Virtually zero power loss/heating on AC mains (unlike a hot primary shunt); immune to Hall-sensor offset drift and `dv/dt` noise (`ACS712`); inherent `3 kV RMS` galvanic safety.
- **Disadvantages & Mitigations:** Measures AC waveforms only (saturates on DC); requires manual pass-through assembly and a `+1.65 V` mid-rail DC bias network for STM32's unipolar `0–3.3 V` ADC.

#### 13. `INA226` — 16-Bit Bidirectional I2C Power Monitor (`VSSOP-10`)
- **Selection Criteria & Role:** High-accuracy DC output voltage, current, and power telemetry (`5–20 V`, `0–3 A`) + programmable fault interrupt ahead of the `4mm` binding posts.
- **Characteristics:** `16-bit` delta-sigma ADC measuring differential shunt voltage (`±81.92 mV` span, **`2.5 µV/LSB`**, `10 µV` max offset) and `VBUS` (`0–36 V`, `1.25 mV/LSB`), internal power multiplier, `400 kHz` I2C (`0x40`), open-drain `ALERT#` output.
- **Advantages Over Alternatives:** Delivers **`0.25 mA/LSB` resolution** across a cool `10 mΩ` (`0.09 W @ 3 A`) Kelvin shunt—`4×` finer than `12-bit INA219` and far cleaner than routing millivolt shunt drops into STM32's 12-bit ADC; offloads `V × I` calculation from CPU.
- **Disadvantages & Mitigations:** I2C polling (`~1 ms`) cannot protect MOSFETs during a sub-5 µs dead short. That's why **`LM5176` `CS/CSG` cycle-by-cycle hardware limiting** handles instant survival while `INA226 + ALERT#` handles accurate telemetry and slower fault trips.

---

## 6. High-Yield Rapid-Fire Interview Questions & Model Answers

1. **Why two stages (`AC -> +24 V -> 5–20 V`) instead of a single variable flyback (`5–20 V`)?**
   - *Answer:* Over a `4:1` output swing (`5 V` to `20 V`), the flyback primary auxiliary winding (`V_aux`) drops `4×` along with `V_out`. If sized for `16 V` at `20 V` out, `V_aux` collapses to `~4 V` at `5 V` out—dropping below `UC3842`'s `10 V` UVLO-off threshold and causing endless brownout resets. Fixing the flyback at `+24.0 V` keeps `V_aux` rock-steady at `+14 V` while giving `LM5176` a clean `24 V` bus.
2. **Why `UC3842` specifically instead of `UC3843`, `UC3844`, or `UC3845`?**
   - *Answer:* `UC3842` and `UC3844` have offline-friendly `16 V ON / 10 V OFF` UVLO (`6 V` hysteresis to survive startup before `N_aux` takes over), whereas `UC3843`/`UC3845` (`8.5 V / 7.9 V`) only have `0.6 V` hysteresis and are meant for low-voltage DC-DC. Meanwhile, `UC3842` supports up to `100%` duty (with our transformer keeping normal max duty `≤ 45%`), whereas `UC3844` hard-caps duty at `50%`.
3. **Why is `Qgd / Qgs < 1` important on `SiRA58DP`?**
   - *Answer:* When the high-side FET turns ON, high `dv/dt` at the switch node (`SW1`/`SW2`) injects current through `Cgd` (`Qgd`) into the low-side FET's gate. Keeping `Qgd / Qgs < 1` ensures the gate stays below `Vth`, preventing destructive shoot-through current without slowing down switching edges.
4. **Why `PA15` & `PB7` for `I2C1` instead of `PB8` & `PB9`?**
   - *Answer:* On `STM32G474` `LQFP-64`, Pin 61 is shared (`PB8-BOOT0`). Putting an `I2C` `4.7 kΩ` pull-up on `PB8` fights the `10 kΩ` `BOOT0` pull-down needed for reliable Main Flash boot. Mapping `I2C1_SCL` (`AF4`) to Pin 51 (`PA15`) and `I2C1_SDA` (`AF4`) to Pin 60 (`PB7`) eliminates that boot-pin conflict completely.
5. **Why is `AMC1311B-Q1` specifically called out over base `AMC1311-Q1`?**
   - *Answer:* Base `AMC1311-Q1` requires `VDD1 = 4.5–5.5 V`, whereas our primary sensing circuit runs at `+3.3 V` (`R_BIAS = 11.5 kΩ` to `+3.3 V`). **`AMC1311B-Q1`** supports **`VDD1 = 3.0–5.5 V`**, matching the `3.3 V` divider directly.
6. **Why does `MBR10100-M3` need special schematic care?**
   - *Answer:* Per [mbr10100_shottkey_diode.pdf](file:///home/tthhongs/build_tthongs/av_iv/smart_programmable_power_supply/DataSheets/mbr10100_shottkey_diode.pdf), **Pin 1 (and the metal case tab) is Cathode**, and **Pin 2 is Anode**—reversing them in footprint/symbol shorts `+24 V` switching pulses directly!
