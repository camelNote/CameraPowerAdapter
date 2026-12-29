# Component Selection & Design Calculations

Engineering derivations and datasheet traceability for every component in [BuckBoostTopology.md](./BuckBoostTopology.md) and [SchematicBOM.md](./SchematicBOM.md).

**Primary local datasheets:**
- `Datasheets/LTC4417.pdf` (Rev. F, 32 pp.)
- `Datasheets/LTC8390.pdf` (Rev. F, 30 pp.)
- `Datasheets/agentDownload/NVMFS5113PLT1G.pdf` (onsemi Rev. 4)
- `Datasheets/agentDownload/CSD18540Q5B.pdf` (TI SLPS488B)
- `Datasheets/agentDownload/TPS54360B.pdf` (TI SNVSB93)
- `Datasheets/agentDownload/TPS7A16.pdf` (TI SBVS171F)
- `Datasheets/agentDownload/LM393.pdf` (TI)
- `Datasheets/agentDownload/TL431.pdf` (TI)
- `Datasheets/agentDownload/SMBJ_Series.pdf` (Bourns)
- Coilcraft `XAL1010-682MED` specs verified from Coilcraft/LCSC catalog (`6.8 µH ±20%`, `8.1 mΩ typ / 8.9 mΩ max DCR`, `21.8 A Isat`, `14.0 A / 18.5 A Irms`, `11.3 × 10 × 10 mm`).

---

## 1. Input Stage & `LTC4417` Priority Selector

| Component | Calculation / Selection Rationale | Datasheet Reference |
|---|---|---|
| **U2** (`LTC4417IGN#TRPBF`) | Fixed pin-assigned priority (`V1` = `IN2` > `V2` = `IN1`), 2.5–36 V operating range, −42 V reverse-battery rating, break-before-make non-overlap switching, 256 ms validation timer, and fast `EN` shut-off (`0.7 µs` typ / `1.4 µs` max vs. `50–100 µs` on `SHDN`). SSOP-24 chosen over QFN for reliable self-assembly. | `LTC4417.pdf` pp. 1–4, 10, 20 |
| **F1, F2** (`0451015.MRL`, 15 A 65 V 2410) | Per operating envelope (150 W cont / 190 W peak on 24–32 V batteries → 6–9 A input; lower/burst duty on 14.4 V batteries), a 15 A 65 V DC ceramic SMD fuse clears short circuits cleanly while staying within ~75–80% continuous derating (≤ 11–12 A cont). Compact 2410 footprint; replaceability not required. | Client Item 7; Littelfuse NANO² 451 |
| **D_TVS1, D_TVS2** (`SMBJ33CA`) | Bidirectional 600 W TVS required for −32 V reverse-polarity compatibility (`V_RWM = 33.0 V` > 32 V max operating, `V_BR = 36.7–40.6 V`, `V_C = 53.3 V @ 11.3 A`). Downstream 60 V FETs, `LT8390` (60 V), `TPS54360B` (65 V), and `TPS7A1650` (60 V) all survive 53.3 V directly. | `LTC4417.pdf` pp. 15, 17; `SMBJ_Series.pdf` |
| **LTC4417 Pin Clamps** (`100 Ω` + `BZT52C39`) | `LTC4417` `V1`, `V2`, `VOUT`, `VS1`, `VS2` pins have a **42 V absolute maximum** (< `SMBJ33CA`'s 53.3 V peak clamp). Because `V1`, `V2`, and `VOUT` draw ≤ 72 µA, a `100 Ω` series resistor drops only ~7 mV (< 120 mV `V_REV` threshold) while limiting 53.3 V surge current into `39 V` Zeners to ~143 mA. **Anti-series pairs** on `V1`/`V2` block −32 V reverse polarity without forward-biasing; a single `BZT52C39` + `10 nF` cap suffices on `VOUT` (`LTC4417` Fig. 10). *(Note: `VS1`/`VS2` tie directly to the FET common sources for gate drive and rely on `C_VS` + `VBUS` bulk capacitance to attenuate brief inductive spikes.)* | `LTC4417.pdf` pp. 2, 3, 18 (Fig. 10) |
| **Q1A/B, Q2A/B** (`NVMFS5113PLT1G`) | Drop-in DFN5 (5×6 mm) replacement for discontinued `NVMFS5A160PLZT1G`. −60 V BVDSS, `10.5 mΩ typ / 14 mΩ max @ −10 V`, `16 mΩ typ / 22 mΩ max @ −4.5 V` (~18 mΩ hot @ `LTC4417`'s −6 V gate clamp), `IDM = −415 A`, `EAS = 315 mJ`. At 6.7 A (150 W @ 24 V), two series FETs dissipate `6.7² × 0.036 = 1.62 W` (`0.81 W`/FET); at 9 A (120 W @ 14.4 V), `2.9 W` (`1.45 W`/FET). | `NVMFS5113PLT1G.pdf` pp. 1–2; `LTC4417.pdf` p. 14 |
| **Slow-Start Gate Network** (`1 kΩ`, `10 nF`, `BAT54`, `100 nF` `CVS`) | `C_SS = 10 nF` satisfies `C_SS ≥ 10 × C_RSS` (`10 × 319 pF = 3.2 nF`); `C_VS = 100 nF = 10 × C_SS`. `R_SS = 1.0 kΩ` slew-limits turn-on inrush when switching from a lower-voltage to higher-voltage battery; `BAT54` (anode to `G1/G2`, cathode to FET gates) bypasses `1 kΩ` during turn-off so OVP still disconnects in ~1 µs. | `LTC4417.pdf` pp. 16–17 (Fig. 8, Eq. 14–16) |
| **UVLO / OV / HYS Dividers** (`140 kΩ`, `2.21 MΩ`, `191 kΩ`, `66.5 kΩ`) | Internal 3% hysteresis gives only 0.38 V at 12.5 V, so external `R_HYS = 140 kΩ` sets `I_OVUV(HYS) = 63 mV / 140 kΩ = 450 nA` (within `50–500 nA`). Separate UV string (`2.21 MΩ / 191 kΩ`) gives `V_UV(fall) = 1.00 × 2401/191 = 12.57 V`, `HYST = 450 nA × 2.21 MΩ = 0.995 V` → `V_UV(rise) = 13.56 V`. Separate OV string (`2.21 MΩ / 66.5 kΩ`) gives `V_OV(rise) = 34.23 V`, `V_OV(fall) = 33.24 V` (above 32 V max battery, below 36 V IC operating ceiling). Pin voltages stay ≤ 4.24 V even at 53.3 V TVS clamp (< 6 V abs max). | `LTC4417.pdf` pp. 4, 12 (Fig. 3, Eq. 1–3) |
| **VBUS Bulk Caps** (`100 µF 50 V` hybrid polymer + `6 × 10 µF 50 V 1210`) | Kept deliberately lean (~127 µF effective at 32 V, vs. ~264 µF effective on `VCAM` at 12 V) so stored energy downstream of the selector cannot spike a 12 V camera after OVP opens `EN` ([ADR-0001](./docs/adr/0001-tracking-latching-ovp-via-selector-en.md)). Replaces the hazardous `2200 µF` polarized electrolytics previously placed ahead of the reverse-polarity FETs. | `LTC4417.pdf` p. 15 (Eq. 13–14); `LTC8390.pdf` p. 20 |

---

## 2. Main Buck-Boost Stage (`LT8390`, `VCAM`)

| Component | Calculation / Selection Rationale | Datasheet Reference |
|---|---|---|
| **U1** (`LT8390EFE#PBF`) | 4–60 V synchronous 4-switch buck-boost controller; seamless buck/buck-boost/boost transitions across 12.5–32 V in and 12/24 V out; ±1.5% VOUT accuracy; 100 mV output CC limit; ±15% spread spectrum; latch-off short protection; TSSOP-28 exposed thermal pad. | `LTC8390.pdf` pp. 1–2, 9–10 |
| **Q3–Q6** (`CSD18540Q5B`) | 60 V NexFET SON 5×6 mm (full margin for 32 V in + 24 V out + switch-node ringing, replacing the marginal 40 V `NCEP40T11G`). Logic-level: `2.6 mΩ typ / 3.3 mΩ max @ V_GS = 4.5 V`, and **`Q_g ≈ 20 nC @ 4.5 V`** (3× lower than `NCEP40T11G`'s 60 nC). Cuts `LT8390` `INTVCC` gate-drive current at 250 kHz to `4 × 20 nC × 250 kHz = 20 mA` → `P_INTVCC ≈ 0.64 W` at 32 V (vs. 1.6 W previously!). | `CSD18540Q5B.pdf` p. 1; `LTC8390.pdf` pp. 19, 21 |
| **L1** (`XAL1010-682MED`, `6.8 µH`) | Shielded composite-core inductor: `DCR = 8.1 mΩ typ`, `I_sat = 21.8 A` (30% drop), `I_rms = 14.0 A (20 °C) / 18.5 A (40 °C)`, height `10.0 mm` (fits under 13.5 mm box ceiling with 1.6 mm PCB). At 250 kHz: buck ripple (`32 V → 12 V`) = `4.41 A`; boost ripple (`12.5 V → 24 V`) = `3.52 A`; slope-comp minimum `L > 10 × 24 V × 2 mΩ / 250 kHz = 1.92 µH` → **3.5× margin**. | `LTC8390.pdf` p. 18; Coilcraft `XAL1010` |
| **R12** (`174 kΩ` 1% 0603) | Sets **`f_SW = 250 kHz`** (interpolated from Table 1: `200 kHz = 226 kΩ`, `300 kHz = 140 kΩ`). `SYNC/SPRD` tied to `INTVCC` for ±15% spread-spectrum EMI reduction. | `LTC8390.pdf` p. 17 (Table 1) |
| **R5** (`2.0 mΩ` 3 W 2512) | Cycle-by-cycle peak inductor limit `I_PEAK = 50 mV / 2.0 mΩ = 25.0 A`. At worst boost corner (190 W @ 12.5 V in: `I_OUT = 7.92 A`, `ΔI_L = 3.52 A`), `R_SENSE(BOOST) = 2×50mV×12.5 / (2×7.92×24 + 3.52×12.5) = 2.95 mΩ` → `2.0 mΩ` provides **32% margin** (matching datasheet's 20–30% guideline). Dissipates only 0.20 W at 10 A. | `LTC8390.pdf` pp. 18–19, 25 |
| **R11** (`10.0 mΩ` 3 W 2512) | Output constant-current limit (`CTRL = VREF ≥ 1.35 V` → 100 mV full scale): `I_LIM = 100 mV / 10.0 mΩ = 10.0 A`. Dissipates `1.00 W` at 10 A limit (`0.39 W` at 150 W / 24 V) — 33% of 3 W 2512 rating. | `LTC8390.pdf` pp. 21–23 |
| **Output Caps** (`8 × 10 µF 50 V 1210` + `2 × 100 µF 35 V` hybrid polymer) | Worst boost output RMS ripple current (`14.4 V → 24 V`, `D = 0.40`): `I_COUT(rms) = I_OUT × √(D/(1−D)) = 5.1 A` @ 150 W (`6.5 A` @ 190 W). Eight `1210` X7R ceramics (`~0.5 mΩ` parallel ESR, ~45 µF effective @ 24 V) absorb ~75–85% of the 250 kHz ripple current, keeping the two `100 µF 35 V` Φ8×10 mm hybrid-polymer cans (~25 mΩ ESR each, ≥ 2 A RMS rated each) well inside their ripple-current rating and height ≤ 10 mm. | Client Item 3; `LTC8390.pdf` pp. 20, 24 |
| **FB & Voltage Select** (`110 kΩ`, `10.0 kΩ`, `9.09 kΩ`, `JP1`, `BSS84`, `2N7002`) | `V_CAM = 1.00 V × (R_top + R_bot) / R_bot`. With `JP1` **OPEN** (fail-safe if broken), `Q_FB_24V` is OFF → `R_bot = 10.0 kΩ` → **12.00 V**. With `JP1` **SHORTED**, `Q_SEL_INV` (`BSS84`) drives `Q_FB_24V` (`2N7002`, `RDS(on) ≈ 2 Ω` ≪ 9.09 kΩ) ON → `R_bot = 4.762 kΩ` → **24.10 V**. | Client Item 12; `LTC8390.pdf` p. 23 |
| **Control Passives** (`C9=100 nF`, `R10=499 kΩ`, `R13=15 kΩ`, `C25=15 nF`, `C10/C18=100 nF`, `C15=4.7 µF`, `C28=1 µF`, `R8=365 kΩ`, `R9=56.2 kΩ`) | Soft-start `t_SS = 1 V × 100 nF / 12.5 µA = 8 ms` (`C9 / C25 = 6.7×`, satisfies 5–10× rule). `R10 = 499 kΩ` selects latch-off on short. `R8/R9` sets secondary UVLO at ~10.2 V on / ~9.1 V off (below `LTC4417`'s 12.5 V floor). `C10/C18 = 100 nF` stores > 250× `CSD18540Q5B` 20 nC gate charge. `C15 + C28` follows datasheet INTVCC noise checklist. | `LTC8390.pdf` pp. 9–10, 21–25 |

---

## 3. Accessory Step-Down Stage (`TPS54360B`, `VACC`)

| Component | Calculation / Selection Rationale | Datasheet Reference |
|---|---|---|
| **U3** (`TPS54360BDDAR`) | 4.5–60 V (65 V abs max), 3.5 A integrated-HS-FET buck in HSOIC-8 PowerPAD; integrated BOOT-recharge FET provides clean low-dropout tracking when `VBUS` drops below ~15 V on a 14.4 V battery; replaces the obsolete fixed-5 V `LM2596SX-5.0`. | `TPS54360B.pdf` pp. 1, 21–22, 28 |
| **R_RT_ACC** (`243 kΩ` 1% 0603) | `R_T(kΩ) = 101756 / f_SW(kHz)^1.008` → `242.5 kΩ` for **`400 kHz`** (`243 kΩ` gives 399 kHz). Well below `f_SW(max_skip) = 3.4 MHz` at `32 V → 14.3 V` (`t_on(min) = 135 ns`) and cleanly separated from `LT8390`'s 250 kHz. | `TPS54360B.pdf` p. 23 (Eq. 25–27) |
| **L2** (`FXL1050-220-M`, `22 µH`) | `L_O(min) = ((32 − 14.3) / (3.0 × 0.30)) × (14.3 / (32 × 400k)) = 22.0 µH`. Gives `I_RIPPLE = 0.90 A` (30%), `I_L(peak) = 3.45 A` < `5.3 A` `I_sat`, `I_rms = 3.01 A` < `5.5 A`, `DCR = 50 mΩ`, low 5.0 mm height. | `TPS54360B.pdf` p. 24 (Eq. 28–31) |
| **D_ACC** (`SS56` / `B560C`, 60 V 5 A) | Matches TI's reference design (`B560C`, SMC). Worst-case conduction + AC loss at `32 V → 14.3 V`, `3 A` (`1−D = 0.55`): `P_D ≈ 0.55 × 3 A × 0.65 V + 0.1 W ≈ 1.2 W` (only ~0.35 W at typical 1 A accessory load). | `TPS54360B.pdf` p. 26 (Eq. 37) |
| **Feedback** (`169 kΩ` / `10.0 kΩ` 1% 0603) | `V_OUT = 0.800 V × (1 + 169 / 10.0) = 14.32 V` (+0.14%). Divider current = `80 µA` (≫ 1 µA min). | `TPS54360B.pdf` p. 28 (Eq. 42) |
| **Input / Output Caps & Comp** (`2× 10 µF` in; `3× 10 µF` + `100 µF 35 V` out; `39.2 kΩ` / `15 nF` / `22 pF`) | Input effective C ≈ 9 µF @ 32 V (≥ 3 µF min). Output effective C ≈ 120 µF → modulator pole `f_p = 278 Hz`; targeting `f_co = 12 kHz` yields `R_COMP = 38.5 kΩ` (`39.2 kΩ`), `C_COMP = 14.6 nF` (`15 nF`), `C_HF = 20.3 pF` (`22 pF`). Reuses the main board's `10 µF 50 V 1210` and `100 µF 35 V` SKUs. | `TPS54360B.pdf` pp. 24–29 (Eq. 32–36, 44–51) |
| **D_TVS_ACC** (`SMBJ15A`) | Unidirectional 600 W TVS (`V_RWM = 15.0 V` > 14.32 V, `V_BR = 16.7–18.5 V`, `V_C = 24.4 V`) protecting 17 V-max accessories from inductive cable/hot-plug spikes. | Client Item 2; `SMBJ_Series.pdf` |

---

## 4. Protection Subsystem (`V_AUX5`, OVP, OTP, Indicators)

| Component | Calculation / Selection Rationale | Datasheet Reference |
|---|---|---|
| **D_OR1, D_OR2** (`BAV21W`, 250 V SOD-123) | Powers `V_AUX5` from `IN1_FUSED` / `IN2_FUSED` ahead of the selector so the OVP latch stays powered after `VBUS` collapses to 0 V. 250 V rating easily blocks −32 V reverse polarity and 53.3 V TVS clamps. | [ADR-0001](./docs/adr/0001-tracking-latching-ovp-via-selector-en.md) |
| **U_LDO** (`TPS7A1650DGNR`, 60 V → 5.0 V; alt `LM2936MX-5.0`) | Replaces the old 5.1 V zener + hot 1 W 2.2 kΩ resistor (0.43 W continuous loss, ±8 °C drift). 3–60 V operating input survives `SMBJ33CA` 53.3 V surges directly; 5 µA Iq; normal idle `V_AUX5` load (~3.5 mA for `TL431` + dividers + `LM2903`) dissipates only ~95 mW at 32 V (~0.35 W when an SCR + red LED is latched — well within HVSSOP-8 EP thermal rating). | `TPS7A16.pdf` pp. 1, 5–6 |
| **U_REF** (`TL431AIDBZR`, 2.495 V ±1%) | Provides accurate OVP threshold independent of `V_AUX5` ±2% LDO tolerance. `R_REF = 1.5 kΩ` sets `I_K = 1.67 mA` (> 1 mA min). Verify SOT-23-3 pinout: 1=K, 2=REF, 3=A. | `TL431.pdf` Table 5-1 |
| **U_CMP** (`LM2903DR` / `LM2903BIDR`, SOIC-8) | Dual open-collector comparator running on `V_AUX5 = 5.0 V`. Chosen over commercial `LM393DR` (0–70 °C) because `LM2903` is rated **−40 °C to +125 °C**, staying well in spec past the 85 °C board OTP trip point. Both comparator reference inputs (`2.495 V` and `2.50 V`) sit inside `V_IVR` (`0..3.0 V` at 5 V supply), guaranteeing valid output polarity even if the sensed input exceeds 3.0 V. Open-collector active-low outputs trigger each SCR latch PNP directly. | `LM393.pdf` pp. 3–4 (Table 4-1, §5.2) |
| **OVP Divider** (`100 kΩ`, `21.5 kΩ`, `17.8 kΩ`, `100 pF`) | Independent of `LT8390.FB` (catches both shorted converter FETs and an open `R_FB_TOP`). Tracks `JP1` via `Q_OVP_24V` (`2N7002`): **14.10 V** (+17.5%) in 12 V mode; **28.12 V** (+17.2%) in 24 V mode — centered in client's 15–20% window. `100 pF` filters HF switching noise (`τ ≈ 1–2 µs`). | Client Item 1; Q13A |
| **OTP Divider** (`NCP18XH103F03RB` 10 kΩ NTC + `1.43 kΩ` + `2× 10 kΩ` + `C_OTP_REF=100 nF`, `C_TH=10 nF`) | Ratiometric off `V_AUX5` (`V_IN− = V_AUX5/2`), canceling LDO tolerance completely. `NCP18XH103F03RB` (`B25/85 = 3434 K`) reaches `1.451 kΩ` at 85 °C → paired with `1.43 kΩ` trips at **~85.5 °C ±2 °C** (safe for the 3D-printed enclosure). Putting `100 nF` (`τ = 500 µs`) on `IN−` and `10 nF` (`τ = 12.5 µs`) on `IN+` guarantees `IN+` leads `IN−` by 40× on cold boot so the OTP latch never false-triggers at power-on. | Murata `NCP18XH103`; Q14 |
| **SCR Latches & LEDs** (`BC807-40`, `BC817-40`, `680 Ω 0603`, `4.7 kΩ 1206`) | Two identical `V_AUX5`-powered 2-transistor SCR latches (`Q_OVP_P/N` and `Q_OTP_P/N`). Driving both red fault LEDs off 5.0 V (`680 Ω` → 4.4 mA, 13 mW) gives constant brightness over 12.5–32 V and eliminates hot 1206/2010 resistors; green output LED runs off `VCAM` via `4.7 kΩ 1206` (0.10 W @ 24 V). | Client Items 9–10 |

---

## 5. Thermal Budget & Silicone Thermal Gap Pad Verification

| Operating Corner | Selector (2× PFET) | 4× `CSD18540Q5B` | `XAL1010-682` | `LT8390` IC | Shunts (`R5`/`R11`) | **Total Main Loss** |
|---|---|---|---|---|---|---|
| **24–28 V → 24 V @ 150 W cont (6.25 A)** | ~1.6 W | ~1.4 W | ~0.9 W | ~0.65 W | ~0.5 W | **~5.0 W** (~96.8% ideal / ~95.5–96.5% incl. trace/AC) |
| **14.4 V → 12 V @ 120 W max (10 A)** | ~2.9 W | ~1.4 W | ~1.15 W | ~0.32 W | ~1.1 W | **~6.9 W** |
| **Typical camera duty (2–4 A burst)** | < 0.4 W | < 0.4 W | < 0.3 W | ~0.4 W | < 0.15 W | **< 1.7 W** |
| **Accessory `TPS54360B` (28 V → 14.3 V)** | — | — | — | — | — | **~0.8 W @ 1 A / ~3.5 W @ 3 A** |

- **Thermal path significance:** Compared to the previous Amazon/AliExpress board (~15–25 W loss), this board reduces heat by **3×–4×**. Conducting the remaining 5–7 W out of the sealed 3D-printed box requires a **1.5–2.0 mm electrically insulating silicone thermal gap pad (3–6 W/m·K, ≥ 4 kV/mm)** between the solder-masked `B.Cu` FET drain copper and the enclosure's `30 × 60 mm` metal magnet (which clamps onto the metal Arriflex camera body). See [ADR-0003](./docs/adr/0003-bottom-thermal-gap-pad-over-magnet.md).
