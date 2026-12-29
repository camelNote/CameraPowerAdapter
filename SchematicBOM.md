# Bill of Materials (BOM) — Camera Power Adapter

Complete LCSC-oriented BOM for the **55 × 80 mm rectangular, 4-layer (2 oz outer copper, ENIG), two-sided (`98 F.Cu / 71 B.Cu`)** Camera Power Adapter (all large, switching, power, and user-facing parts on `F.Cu`; 71 low-profile `0603`/`0805` non-switching passives on `B.Cu` strictly outside the `30 × 55 mm` magnet keepout).  
All passives are **`0603` minimum** for self-assembly; every key part matches [BuckBoostTopology.md](./BuckBoostTopology.md) and [ComponentSelection.md](./ComponentSelection.md).

> **LCSC ordering note:** Verify live stock before checkout; common passives (`0603`/`1206` resistors, `0603` MLCCs, LEDs) can use any 1% / X7R / C0G equivalent from Yageo, Uni-Royal, Samsung, or Murata. Specialty parts have explicit verified LCSC `C`-numbers below.

---

## 1. Integrated Circuits (ICs)

| Ref | Qty | Part Number | Package | LCSC # | Function / Subsystem |
|---|---|---|---|---|---|
| `U1` | 1 | `LT8390EFE#PBF` | TSSOP-28-EP | `C111660` | Main 4-switch synchronous buck-boost controller (`VCAM`, 250 kHz) |
| `U2` | 1 | `LTC4417IGN#TRPBF` | SSOP-24 | `C688509` | Dual-input prioritized PowerPath selector (`IN2 > IN1`, UV/OV, OVP disconnect) |
| `U3` | 1 | `TPS54360BDDAR` | HSOIC-8-EP (DDA) | `C524806` | Accessory 60 V, 3.5 A step-down regulator (`VACC` = 14.3 V, 3 A, 400 kHz) |
| `U_LDO` | 1 | `TPS7A1650DGNR` *(alt: `LM2936MX-5.0/NOPB`)* | HVSSOP-8-EP *(alt: SOIC-8)* | `C468238` *(alt: `C130419`)* | 60 V-rated 5.0 V micropower LDO (`V_AUX5` for OVP/OTP/LEDs) |
| `U_CMP` | 1 | `LM2903DR` *(alt: `LM2903BIDR`)* | SOIC-8 | `C5214192` *(alt: `C2869804`)* | Dual open-collector comparator, **−40 to +125 °C** (Ch A = Output OVP, Ch B = Over-Temp) |
| `U_REF` | 1 | `TL431AIDBZR` | SOT-23-3 | `C166127` | 2.495 V ±1% precision voltage reference for OVP (Pin 1=K, 2=REF, 3=A — **do not sub TL432**) |

---

## 2. Power MOSFETs & Small-Signal Transistors

| Ref | Qty | Part Number | Package | LCSC # | Function / Subsystem |
|---|---|---|---|---|---|
| `Q1A, Q1B, Q2A, Q2B` | 4 | `NVMFS5113PLT1G` | DFN5 (SO-8FL, 5×6) | `C604582` | −60 V P-channel back-to-back selector FETs (2 per input channel; thermal vias in drain) |
| `Q3, Q4, Q5, Q6` | 4 | `CSD18540Q5B` | SON 5×6 (Q5B) | `C86513` | 60 V N-channel logic-level buck-boost FETs (2.6 mΩ @ 4.5 V, ~20 nC Qg; thermal vias in drain) |
| `Q_SEL_INV` | 1 | `BSS84` | SOT-23 | `C114481` | P-channel inverter for fail-safe `JP1` voltage-select bridge (open = 12 V, shorted = 24 V) |
| `Q_FB_24V, Q_OVP_24V` | 2 | `2N7002` | SOT-23 | `C65189` *(alt: `C83531`)* | N-channel low-side switches for `LT8390` FB and independent OVP 24 V divider legs |
| `Q_OVP_P, Q_OTP_P` | 2 | `BC807-40` | SOT-23 | `C713674` | PNP halves of the discrete 2-transistor OVP and OTP SCR latches |
| `Q_OVP_N, Q_OVP_EN, Q_OVP_LED, Q_OTP_N, Q_OTP_OFF, Q_OTP_LED, Q_PGOOD` | 7 | `BC817-40` | SOT-23 | `C713676` | NPN halves of OVP/OTP SCR latches, `LTC4417` `EN` / `LT8390` `EN/UVLO` pull-downs, and fault LED drivers |

---

## 3. Protection, Diodes & Indicator LEDs

| Ref | Qty | Part Number | Package | LCSC # | Function / Subsystem |
|---|---|---|---|---|---|
| `F1, F2` | 2 | `0451015.MRL` (Littelfuse) | 2410 SMD | `C44480` | 15 A, 65 V very-fast SMD fuses on `IN2` and `IN1` (ahead of TVS & selector) |
| `D_TVS1, D_TVS2` | 2 | `SMBJ33CA` (Littelfuse / Brightking) | SMB (DO-214AA) | `C83325` *(alt: `C78420`)* | 33 V bidirectional 600 W input surge TVS on `IN2_FUSED` and `IN1_FUSED` |
| `D_TVS_ACC` | 1 | `SMBJ15A` *(alt: `SMAJ15A`)* | SMB (DO-214AA) | `C669039` | 15 V unidirectional 600 W surge clamp across `VACC` (protects 17 V-max accessories) |
| `D_ACC` | 1 | `SS56` *(alt: `B560C`)* | SMC (DO-214AB) | `C5155171` | 60 V, 5 A Schottky catch diode for `TPS54360B` (`VACC`) |
| `D_SS1, D_SS2` | 2 | `BAT54` | SOT-23 | `C85084` *(alt: `C82897`)* | 30 V Schottky fast turn-off bypass across `LTC4417` 1 kΩ slow-start gate resistors (anode to `G1/G2`) |
| `D_OR1, D_OR2` | 2 | `BAV21W` | SOD-123 | `C191022` *(alt: `C2903907`)* | 250 V, 200 mA input diode-OR feeding `V_AUX5` LDO (survives −32 V rev & 53 V surges) |
| `D_Z1–D_Z5` | 5 | `BZT52C39` | SOD-123 | `C2111` *(alt: `C382846`)* | 39 V 500 mW Zener clamps on `LTC4417` pins (2× anti-series on `V1`, 2× anti-series on `V2`, 1× on `VOUT`) |
| `D_GRN_OUT` | 1 | Green SMD LED (e.g., `KT-0805G` / `17-215/G6C`) | 0805 or 0603 (`F.Cu`) | Standard LCSC | Green indicator: `VCAM` output present |
| `D_RED_FLT, D_RED_OTP` | 2 | Red SMD LED (e.g., `KT-0805R` / `17-215/R6C`) | 0805 or 0603 (`F.Cu`) | Standard LCSC | Red indicators: converter/OVP fault (`D_RED_FLT`) and over-temp latch (`D_RED_OTP`) |
| `D5, D6` | 2 (DNP) | `SS56` / `B560C` *(footprint only)* | SMC / SMB | DNP | Optional `LT8390` dead-time Schottkys across `Q4` and `Q3` (leave DNP unless bench-needed) |

---

## 4. Magnetics & Thermal Sensor

| Ref | Qty | Part Number | Package | LCSC # | Function / Subsystem |
|---|---|---|---|---|---|
| `L1` | 1 | `XAL1010-682MED` (Coilcraft) | 11.3 × 10.0 × 10.0 mm SMD | `C3911637` | Main buck-boost inductor: 6.8 µH, 8.1 mΩ typ DCR, 21.8 A Isat, 14/18.5 A Irms (place top corner off magnet) |
| `L2` | 1 | `FXL1050-220-M` (cjiang) *(alt: `CKST1206-22uH/M`)* | 10.0 × 10.0 × 5.0 mm SMD | `C5359266` | Accessory buck inductor: 22 µH, 5.5 A Irms, 5.3 A Isat, 50 mΩ DCR (place opposite top corner off magnet) |
| `TH1` | 1 | `NCP18XH103F03RB` (Murata) | 0603 | `C13564` | 10 kΩ ±1% NTC thermistor (`B25/85 = 3434 K`), mounted tight against `CSD18540Q5B`/`L1` copper (~85.5 °C trip) |

---

## 5. Capacitors (All Ceramics ≥ 0603, Power Ceramics 1210 X7R 50 V)

| Ref | Qty | Value & Rating | Package | MPN / LCSC # | Function / Subsystem |
|---|---|---|---|---|---|
| `C_BUS1–4`, `C_ACC_IN1–2`, `C_CAM1–8`, `C_ACC_OUT1–3` | **17** | `10 µF, 50 V, X7R, ±10%` | **1210** | `CL32B106KBJNNNE` / **`C138687`** | Power ceramics: 4× `LT8390` in, 2× `TPS54360B` in, **8× `VCAM` out** (Item 3), 3× `VACC` out |
| `C_CAM_BULK1–2`, `C_ACC_BULK` | **3** | `100 µF, 35 V` SMD hybrid-polymer | **Φ8 × 10 mm** SMD can | `GAM35V100M8X10` / **`C53446710`** *(alt: Panasonic `EEH-ZA1V101P`)* | **2× `VCAM` output bulk cans** (Item 3, height ≤ 10 mm) + 1× `VACC` output bulk |
| `C_VBUS_BULK` | **1** | `100 µF, 50 V` SMD hybrid-polymer | **Φ10 × 10.5 mm** SMD can | `EEH-ZA1H101P` / **`C109086`** *(alt: `50PEV100M10X10.5` / `C2161609`)* | Lean `VBUS` switchover hold-up bulk cap (50 V rated; keeps OVP stored energy low) |
| `C15`, `C_AUX_OUT` | 2 | `4.7 µF, 25 V, X7R` | 0805 | Standard LCSC | `LT8390` `INTVCC` bypass + `TPS7A1650` `V_AUX5` output cap |
| `C_AUX_IN` | 1 | `1 µF, 50 V, X7R` | 0805 | Standard LCSC | `TPS7A1650` `V_OR` input bypass |
| `C8, C24, C28` | 3 | `1 µF, 50 V, X7R` | 0603 | Standard LCSC | `LT8390` local bypasses: `VIN`, `VOUT`, and extra pin-adjacent `INTVCC` cap |
| `C16` | 1 | `470 nF, 25 V, X7R` | 0603 | Standard LCSC | `LT8390` `VREF` bypass |
| `C_IN1, C_IN2, C_VS1, C_VS2, C9, C10, C17, C18, C26, C27, C_BOOT_ACC, C_CMP, C_OTP_REF` | **13** | `100 nF, 50 V, X7R` | 0603 | Standard LCSC | Input/VS/boot/SS/ISMON/Kelvin/comparator decoupling + OTP `IN−` startup delay (`τ = 500 µs`) |
| `C25, C_ACC_COMP` | 2 | `15 nF, 50 V, X7R` | 0603 | Standard LCSC | `LT8390` `VC` comp + `TPS54360B` `COMP` series zero cap |
| `C_SS1, C_SS2, C_VOUT_F, C_TH, C_OTP_BLD` | **5** | `10 nF, 50 V, X7R` | 0603 | Standard LCSC | `LTC4417` slow-start gate caps (Item 8), `LTC4417` `VOUT` RC filter, NTC `TH_NODE` filter (`τ = 12.5 µs`), OTP SCR B–E noise filter |
| `C_OVP_FILT` | 1 | `100 pF, 50 V, C0G/NP0` | 0603 | Standard LCSC | OVP divider HF noise filter (~1–2 µs) |
| `C_ACC_HF` | 1 | `22 pF, 50 V, C0G/NP0` | 0603 | Standard LCSC | `TPS54360B` `COMP` HF pole cap |
| `C_VC_HF` | 1 (DNP) | `TBD pF, 50 V, C0G` | 0603 | DNP | Optional `LT8390` `VC` HF pole pad for bench tuning |

---

## 6. Resistors (All ≥ 0603, 1% Precision)

| Ref | Qty | Value | Power / Pkg | MPN / LCSC # | Function / Subsystem |
|---|---|---|---|---|---|
| `R5` | 1 | **`2.0 mΩ`** 1% | **3 W, 2512** | `HoLLR2512-3W-2mR-1%` / **`C2994640`** | `LT8390` inductor peak sense (`SW1`↔`L1`, 25 A peak limit) |
| `R11` | 1 | **`10.0 mΩ`** 1% | **3 W, 2512** | `HoLLR2512-3W-10mR-1%` / **`C5123646`** | `LT8390` output CC sense (`VOUT_REG`↔`VCAM`, **10.0 A** limit) |
| `R_LED_GRN` | 1 | `4.7 kΩ` 1% | **0.25 W, 1206** | Standard LCSC | Green `VCAM` output-present LED series resistor (0.10 W @ 24 V) |
| `R_UV1_T, R_UV2_T, R_OV1_T, R_OV2_T` | 4 | `2.21 MΩ` 1% | 0603 | Standard LCSC | `LTC4417` UV (12.57 V/13.56 V) & OV (34.2 V/33.2 V) top resistors |
| `R10` | 1 | `499 kΩ` 1% | 0603 | Standard LCSC | `LT8390` `SS`→`VREF` (selects latch-off on short) |
| `R8` | 1 | `365 kΩ` 1% | 0603 | Standard LCSC | `LT8390` `EN/UVLO` top resistor |
| `R_RT_ACC` | 1 | `243 kΩ` 1% | 0603 | Standard LCSC | `TPS54360B` `RT/CLK` → **400 kHz** |
| `R_UV1_B, R_UV2_B` | 2 | `191 kΩ` 1% | 0603 | Standard LCSC | `LTC4417` UV bottom resistors (12.57 V cut-off) |
| `R12` | 1 | `174 kΩ` 1% | 0603 | Standard LCSC | `LT8390` `RT` → **250 kHz** |
| `R_ACC_TOP` | 1 | `169 kΩ` 1% | 0603 | Standard LCSC | `TPS54360B` FB top resistor (**14.32 V**) |
| `R_HYS` | 1 | `140 kΩ` 1% | 0603 | Standard LCSC | `LTC4417` `HYS` resistor (450 nA → 1.0 V UV/OV hysteresis) |
| `R_FB_TOP` | 1 | `110 kΩ` 1% | 0603 | Standard LCSC | `LT8390` FB top resistor (12.00 V / 24.10 V) |
| `R_EN_PU, R_SHDN_PU, R_SEL_PU, R_SEL_PD, R_OVP_TOP` | 5 | `100 kΩ` 1% | 0603 | Standard LCSC | `LTC4417` `EN`/`SHDN` pull-ups, `JP1` pull-up/down, OVP divider top |
| `R_OV1_B, R_OV2_B` | 2 | `66.5 kΩ` 1% | 0603 | Standard LCSC | `LTC4417` OV bottom resistors (34.2 V input OV cut-off) |
| `R9` | 1 | `56.2 kΩ` 1% | 0603 | Standard LCSC | `LT8390` `EN/UVLO` bottom resistor |
| `R_OVP_HOLD, R_OTP_HOLD` | 2 | `47 kΩ` 1% | 0603 | Standard LCSC | OVP & OTP SCR PNP base hold-off pull-ups (`V_AUX5`) |
| `R_ACC_COMP` | 1 | `39.2 kΩ` 1% | 0603 | Standard LCSC | `TPS54360B` `COMP` series resistor |
| `R_OVP_BOT1` | 1 | `21.5 kΩ` 1% | 0603 | Standard LCSC | OVP bottom resistor (12 V mode → **14.10 V** trip) |
| `R_OVP_BOT2` | 1 | `17.8 kΩ` 1% | 0603 | Standard LCSC | OVP 24 V-mode parallel resistor (→ **28.12 V** trip) |
| `R13` | 1 | `15 kΩ` 1% | 0603 | Standard LCSC | `LT8390` `VC` compensation series resistor |
| `R_FB_BOT1, R_ACC_BOT, R30, R_OTP_REF1, R_OTP_REF2, R_OVP_BLD, R_OTP_BLD` | 7 | `10.0 kΩ` 1% | 0603 | Standard LCSC | `LT8390`/`TPS54360B` FB bottoms, `PGOOD` pull-up, OTP `V_AUX5/2` ref, SCR B-E bleeds |
| `R_FB_BOT2` | 1 | `9.09 kΩ` 1% | 0603 | Standard LCSC | `LT8390` 24 V-mode parallel FB resistor (`JP1` shorted → 24.10 V) |
| `R_OVP_B1–B3, R_OTP_B1–B3, R31` | 7 | `4.7 kΩ` 1% | 0603 | Standard LCSC | Base resistors for OVP/OTP SCR NPNs, shutdown NPNs, LED NPNs, and `Q_PGOOD` |
| `R_REF` | 1 | `1.5 kΩ` 1% | 0603 | Standard LCSC | `TL431` cathode bias from `V_AUX5` (1.67 mA) |
| `R_OTP_TOP` | 1 | `1.43 kΩ` 1% | 0603 | Standard LCSC | NTC top divider resistor (**~85.5 °C** trip; swap to retune) |
| `R_SS1, R_SS2, R_OVP_TRIG, R_OVP_LIM, R_OTP_TRIG, R_OTP_LIM` | 6 | `1.0 kΩ` 1% | 0603 | Standard LCSC | `LTC4417` slow-start series resistors (Item 8) + OVP/OTP SCR trigger & current-limit resistors |
| `R_LED_FLT, R_LED_OTP` | 2 | `680 Ω` 1% | 0603 | Standard LCSC | Red fault & over-temp LED series resistors on `V_AUX5` (4.4 mA, 13 mW) |
| `R_CLAMP_V1, R_CLAMP_V2, R_CLAMP_VOUT` | 3 | `100 Ω` 1% | 0603 | Standard LCSC | Series current-limiting resistors for `LTC4417` 39 V Zener pin clamps |

---

## 7. Connectors, Solder Bridge & Mechanical / Thermal Hardware

| Ref | Qty | Part / Specification | Footprint / Dimensions | Function & Engineering Significance |
|---|---|---|---|---|
| `In1Pos, In2Pos, INPUT_GND, OutPos, OutNeg, A1` (`J101–J106`) | 6 | M3 solder-on SMT threaded standoffs / M3 plated pad-via terminals (e.g., Keystone `24861` / PEM `SMTSO-M3` or equivalent M3 brass ring-terminal inserts) | `MountingHole:MountingHole_3.2mm_M3_Pad_Via` *(or `footprints:MG_ThermalTab_M3`)* | High-current bolted brass ring-terminal connections with **one ground port per side**: top row `In1Pos` (`J101`), single `INPUT_GND` (`J103`), `In2Pos` (`J102`), and top-right `A1` (`J106`, `VACC`, off magnet) for the 3 accessory ports; bottom row `OutPos` (`J104`, `VCAM`) and single shared output ground `OutNeg` (`J105`, `GND`, serving both `VCAM` and `VACC` return; `A2`/`J107` removed). |
| `JP1` | 1 | 2-pad PCB solder bridge (no physical part) | Custom 2-pad solder jumper on `F.Cu` | **Fail-safe voltage select:** OPEN = 12 V (safe default if unbridged or cracked), SHORTED = 24 V. Labelled directly on silkscreen. |
| **`TPAD1`** | **1** | **Electrically insulating silicone thermal gap pad** — **1.5–2.0 mm thick** (match PCB-to-magnet air gap), **3–6 W/m·K**, **≥ 4 kV/mm** dielectric breakdown (e.g., Laird Tflex HD300 / Bergquist GP3000S30 / Gelid GP-Extreme / 3M 5590H, cut to ~`30 × 55 mm` covering the `30.0 × 54.2 mm` exposed ENIG `B.Cu` thermal pad under the 8 FETs + `U1`/`U3`) | Non-PCB mechanical item (applied to `B.Cu` over magnet; marked by dashed `B.SilkS` outline) | **STRICTLY MANDATORY thermal & electrical safety interface ([ADR-0003](./docs/adr/0003-bottom-thermal-gap-pad-over-magnet.md)):** Replaces the dropped top heatsinks by conducting ~5–7 W of continuous converter/selector heat directly from the **intentionally exposed ENIG gold copper thermal padding** on `B.Cu` (11 `B.Mask` openings covering the 8 live FET drain islands + surrounding `GND` thermal pad, separated by `≥ 0.90 mm` solder-mask dams) into the enclosure's metal magnet and Arriflex camera body. Because ENIG copper is intentionally unmasked for lower thermal resistance, **`TPAD1` (`≥ 4 kV/mm`) is strictly mandatory** to electrically isolate the exposed live FET drain islands (`IN1`/`IN1_FUSED`, `IN2`/`IN2_FUSED`, `VBUS`, `SW1`, `SW2`, `VOUT_REG`) and `GND` thermal pad from the conductive magnet—never operate without `TPAD1` or substitute a conductive pad. |
