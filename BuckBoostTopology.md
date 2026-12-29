# Camera Power Adapter — Hardware Build Guide

Complete circuit, layout, and KiCad build guide for the **55 × 80 mm rectangular, 4-layer (2 oz outer copper)** Arriflex vintage film camera power adapter.

> Canonical rail and block names follow [CONTEXT.md](./CONTEXT.md): `IN1`, `IN2`, `VBUS`, `VCAM`, `VACC`.  
> Every value is verified against the datasheets in `Datasheets/` and `Datasheets/agentDownload/` and cross-referenced to LCSC parts in [SchematicBOM.md](./SchematicBOM.md) and derivations in [ComponentSelection.md](./ComponentSelection.md).  
> Key architectural trade-offs are recorded in [docs/adr/](./docs/adr/).

---

## 1. System Architecture & Operating Envelope

```
IN2 (Priority, 12.5–32 V) ──[F1 15A]──┬─[SMBJ33CA]──[Q1A/Q1B NVMFS5113PLT1G]─┐
                                      │                                       ├─► VBUS (12.5–32 V)
IN1 (Fallback, 12.5–32 V) ──[F2 15A]──┼─[SMBJ33CA]──[Q2A/Q2B NVMFS5113PLT1G]─┘     │
                                      │                                             ├──► U1 LT8390 4-Sw Buck-Boost ──► VCAM (12 V / 24 V, 10 A lim, 150 W cont / 190 W pk)
                          [D_OR1/D_OR2 BAV21W]                                      │       (XAL1010-682 6.8 µH, 4× CSD18540Q5B, 250 kHz)
                                      │                                             │
                                      ▼                                             └──► U3 TPS54360B Buck ──► VACC (14.3 V, 3 A, SMBJ15A clamp)
                            U_LDO TPS7A1650 (5.0 V)                                         (FXL1050-220-M 22 µH, 400 kHz, SS56)
                                      │
                                      ├──► U_CMP-A (LM2903) Tracking Output OVP (+17.5%) ──► SCR Latch ──► LTC4417 EN (low = open input in ~1 µs) + Red Fault LED
                                      └──► U_CMP-B (LM2903) Ratiometric OTP (~85 °C NTC) ──► SCR Latch ──► LT8390 EN/UVLO (low) + Red Over-Temp LED
```

| Parameter | Specification |
|---|---|
| **Inputs (`IN2` priority > `IN1` fallback)** | 12.5 V – 32.0 V operating; −32 V reverse-polarity protected; 15 A SMD fuse + `SMBJ33CA` per channel; single shared `INPUT_GND` |
| **Input UVLO / OV window (`LTC4417`)** | Cut-off at **12.57 V**, reconnect at **13.56 V** (1.0 V hysteresis); input OV cut-off at **34.2 V** (reconnect 33.2 V) |
| **Main camera output (`VCAM`)** | **12.0 V** (solder bridge `JP1` open — fail-safe) or **24.1 V** (`JP1` shorted); **10.0 A** CC limit; **150 W continuous / 190 W peak** on 24–32 V batteries (lower/burst duty on 14.4 V batteries) |
| **Accessory output (`VACC`)** | **14.3 V, 3.0 A** step-down (`TPS54360B`, 400 kHz) fed from `VBUS`; powers all three 17 V-max accessory ports exclusively via `A1` (sharing the single output ground port `OutNeg` with `VCAM`; low-dropout tracks `VBUS` below ~15 V); `SMBJ15A` surge clamp |
| **Output OVP** | Independent tracking divider (+17.5%: **14.1 V** in 12 V mode / **28.1 V** in 24 V mode), latching, powered from `V_AUX5` (input diode-OR), pulls `LTC4417` `EN` low (~1 µs disconnect) |
| **Board over-temp protection** | Ratiometric `10 kΩ` NTC + `LM2903` + 2-transistor SCR latch at **~85.5 °C** nominal, pulls `LT8390` `EN/UVLO` low until power-cycled |
| **Indicators (all `F.Cu`)** | **Green** (`VCAM` present), **Red Fault** (`LT8390` `PGOOD` fault OR Output OVP latch), **Red Over-Temp** (OTP latch) |
| **PCB & Thermal** | **55 × 80 mm rectangle**, 4 layers, **2 oz outer / 1 oz inner**, ENIG finish, **two-sided placement (98 `F.Cu` / 71 `B.Cu`)**: all large, switching, power, and user-facing parts on `F.Cu`; 71 low-profile `0603`/`0805` non-switching passives on `B.Cu` strictly outside the `30 × 55 mm` magnet footprint (`≥ 1.5 mm` keepout; `1.92 mm` min); solid internal `GND` plane (`In1.Cu`); **174 thermal vias** (**92 VIPPO** in all 8 FET drains + `U1`/`U3`/`U201` EPs + **82 `GND` stitching vias**) → **`30.0 × 54.2 mm` exposed ENIG `B.Cu` thermal padding** (8 live FET drain islands + surrounding `GND` thermal pad with 11 `B.Mask` openings separated by `≥ 0.90 mm` solder-mask dams) → **mandatory** electrically insulating silicone gap pad (`TPAD1`, `≥ 4 kV/mm`) to enclosure magnet |
| **Assembly constraint** | Self-assembled; **0603 minimum** passive footprint across the entire board |

---

## 2. Subsystem 1 — Input Protection & `LTC4417` Priority Selector

### 2.1 Power Path (`IN2` → Ch1, `IN1` → Ch2)
1. **Input terminals (top edge):** `In2Pos` (`IN2`), `In1Pos` (`IN1`), and one shared `INPUT_GND` (`GND`) via `MG_ThermalTab_M3` M3 solder-on standoffs.
2. **Fuses (ahead of TVS and FETs):**
   - `F1` (`0451015.MRL`, 15 A 65 V 2410): `IN2` → `IN2_FUSED`.
   - `F2` (`0451015.MRL`, 15 A 65 V 2410): `IN1` → `IN1_FUSED`.
3. **Input TVS & ceramics (strictly non-polarized ahead of selector!):**
   - `D_TVS1` (`SMBJ33CA`) across `IN2_FUSED` ↔ `GND`; `D_TVS2` (`SMBJ33CA`) across `IN1_FUSED` ↔ `GND`.
   - `C_IN2`, `C_IN1` = `100 nF 50 V X7R 0603` close to the outer FET drains. **Never** put polarized electrolytics ahead of the selector PFETs (they fail destructively on −32 V reverse polarity).
4. **Back-to-back 60 V P-channel MOSFETs (`NVMFS5113PLT1G`, DFN5):**
   - **Channel 1 (`IN2`, highest priority):** `Q1A` drain → `IN2_FUSED`, `Q1A` source + `Q1B` source → `VS1`, `Q1B` drain → `VBUS`; gates tied together (`G1_FET`).
   - **Channel 2 (`IN1`, fallback):** `Q2A` drain → `IN1_FUSED`, `Q2A` source + `Q2B` source → `VS2`, `Q2B` drain → `VBUS`; gates tied together (`G2_FET`).

### 2.2 Selector Slow-Start Gate Network (`LTC4417` Fig. 8)
Identical network on both channels (`G1` → `G1_FET` and `G2` → `G2_FET`):
- `R_SS1` / `R_SS2` = **`1.0 kΩ`** (1%, 0603) between `LTC4417` `G1`/`G2` and `G1_FET`/`G2_FET`.
- `C_SS1` / `C_SS2` = **`10 nF 50 V X7R`** (0603) between `G1_FET`/`G2_FET` and `VBUS`.
- `D_SS1` / `D_SS2` = **`BAT54`** (SOT-23) in parallel with `R_SS1`/`R_SS2`: **anode to `LTC4417` `G1`/`G2`, cathode to `G1_FET`/`G2_FET`**. This orientation enforces slow turn-on (limiting inrush into `VBUS`) while bypassing the 1 kΩ resistor on turn-off so OVP snaps the PFETs open in ~1 µs.
- `C_VS1` / `C_VS2` = **`100 nF 50 V X7R`** (0603, `10 × C_SS` per datasheet p. 17) from `VS1`/`VS2` to `GND`.

### 2.3 `LTC4417` 42 V Pin Surge Protection & UV/OV/HYS Dividers
Because `SMBJ33CA` can clamp up to 53.3 V during a heavy 11 A surge while `LTC4417`'s `V1`, `V2`, and `VOUT` pins have a **42 V absolute maximum**, add low-current RC/Zener clamps at the IC pins:
- `IN2_FUSED` → `100 Ω 0603` → `U2.V1` (pin 24), clamped to `GND` by **two `BZT52C39` in anti-series** (cathode-to-cathode, ±39.7 V bidirectional so −32 V reverse polarity does not forward-bias the Zener!).
- `IN1_FUSED` → `100 Ω 0603` → `U2.V2` (pin 23), clamped to `GND` by **two `BZT52C39` in anti-series**.
- `VBUS` → `100 Ω 0603` → `U2.VOUT` (pin 15), bypassed with `10 nF 50 V 0603` (`LTC4417` Fig. 10) and a single `BZT52C39` (cathode to `U2.VOUT`, anode to `GND`).

**UVLO (12.57 V off / 13.56 V on) & Input OV (34.2 V off / 33.2 V on):**
- `R_HYS` = **`140 kΩ`** (1%, 0603) from `U2.HYS` (pin 3) to `GND` → sets `I_OVUV(HYS) = 450 nA`.
- **UV1 & UV2 (independent strings from `IN2_FUSED` / `IN1_FUSED`):** `R_UV_TOP = 2.21 MΩ` (1%, 0603), `R_UV_BOT = 191 kΩ` (1%, 0603).
- **OV1 & OV2 (independent strings from `IN2_FUSED` / `IN1_FUSED`):** `R_OV_TOP = 2.21 MΩ` (1%, 0603), `R_OV_BOT = 66.5 kΩ` (1%, 0603).
- **Control & unused pins:**
  - `U2.EN` (pin 1): pulled up to `V_AUX5` via `100 kΩ 0603`; pulled to `GND` by `Q_OVP_EN` (`BC817-40`) when Output OVP latches.
  - `U2.SHDN` (pin 2): pulled up to `V_AUX5` (5.0 V) via `100 kΩ 0603` (never leave floating, and keeps `SHDN` strictly below the 36 V recommended / 42 V abs-max ceiling).
  - `U2.V3`, `VS3`, `UV3`, `OV3`, `G3`: tied directly to `GND`. `VALID1–3`, `CAS`: NC (or optional test points).

### 2.4 Lean `VBUS` Bulk Capacitance
Keep `VBUS` capacitance modest so stored 32 V charge cannot dangerously spike `VCAM` after an OVP disconnect (see [ADR-0001](./docs/adr/0001-tracking-latching-ovp-via-selector-en.md)):
- `1 × 100 µF 50 V` SMD hybrid-polymer can (`EEH-ZA1H101P` or `50PEV100M10X10.5`) near the selector output for switchover hold-up.
- `4 × 10 µF 50 V X7R 1210` tight at the `LT8390` buck leg (`Q6`/`Q4`) + `1 µF 50 V 0603` at `U1.VIN`.
- `2 × 10 µF 50 V X7R 1210` tight at `U3` (`TPS54360B`) `VIN`.

---

## 3. Subsystem 2 — `LT8390` Main Buck-Boost Converter (`VCAM`)

### 3.1 Power Train (`250 kHz`, `6.8 µH`, `10 A` CC Limit)
```
VBUS ─┬─ Q6 [Buck HS, TG1] ── SW1 ── R5 (2.0 mΩ) ── L1 (6.8 µH) ── SW2 ── Q3 [Boost HS, TG2] ─┬─ VOUT_REG ── R11 (10 mΩ) ── VCAM
      │                        │                                                                │
      │                  Q4 [Buck LS, BG1]                                               Q5 [Boost LS, BG2]
      │                        │                                                                │
     GND                      GND                                                              GND
```
- **MOSFETs (`Q3–Q6`):** 4× TI **`CSD18540Q5B`** (60 V, SON 5×6 mm, 2.6 mΩ typ @ 4.5 V, ~20 nC Qg).
- **Main Inductor (`L1`):** Coilcraft **`XAL1010-682MED`** (`6.8 µH`, 8.1 mΩ typ DCR, 21.8 A Isat, 14 A/18.5 A Irms, 11.3 × 10 × 10 mm). Place in a **top corner off the enclosure magnet**.
- **Inductor current sense (`R5`):** **`2.0 mΩ` 3 W 2512** (`HoLLR2512-3W-2mR-1%`) between `SW1` and `L1` → **25 A** cycle-by-cycle peak limit. Route `LSP`/`LSN` as a tight Kelvin pair with `C27 = 100 nF 0603` right at `U1`.
- **Output current sense (`R11`):** **`10.0 mΩ` 3 W 2512** (`HoLLR2512-3W-10mR-1%`) between `VOUT_REG` and `VCAM` → **10.0 A** constant-current limit (`CTRL` tied to `VREF`). Route `ISP`/`ISN` as a tight Kelvin pair with `C26 = 100 nF 0603` right at `U1`.
- **Output capacitors (`VCAM`):**
  - **8 × `10 µF 50 V X7R 1210`** (`CL32B106KBJNNNE`) right at `Q3`/`Q5` and `VCAM` to absorb ~75–85% of the 250 kHz switching ripple.
  - **2 × `100 µF 35 V` SMD hybrid-polymer cans** (`GAM35V100M8X10`, Φ8 × 10 mm) in parallel for bulk energy storage and low-frequency damping, comfortably inside their ripple-current rating.
  - `C24 = 1 µF 50 V 0603` locally at `U1.VOUT` (`VOUT_REG`).
- **Optional DNP footprints:** `D5` (across `Q4`: K→`SW1`, A→`GND`) and `D6` (across `Q3`: K→`VOUT_REG`, A→`SW2`), SMC 60 V Schottky (`SS56` / `B560C`) — leave unpopulated unless bench testing shows efficiency/ringing benefit.

### 3.2 `LT8390` Control & Support Pins (`U1`, TSSOP-28 EP)
| Pin(s) | Net / Connection | Value & Purpose |
|---|---|---|
| `1, 4, 25, 28` | `BG1`, `TG1`, `TG2`, `BG2` | Direct short traces to `Q4`, `Q6`, `Q3`, `Q5` gates |
| `2↔3`, `27↔26` | `BST1↔SW1`, `BST2↔SW2` | `C10`, `C18` = **`100 nF 50 V X7R 0603`** right at `U1` |
| `7` (`VIN`) | `VBUS` | `C8 = 1 µF 50 V 0603` local bypass |
| `8` (`INTVCC`) | `INTVCC` (5 V) | `C15 = 4.7 µF 25 V 0805` + `C28 = 1 µF 25 V 0603` right at pin |
| `9` (`EN/UVLO`) | `EN_8390` | `R8 = 365 kΩ`, `R9 = 56.2 kΩ` (~10.2 V on / ~9.1 V off) + `Q_OTP_OFF` collector |
| `10` (`TEST`) | `GND` | Mandatory direct ground |
| `11, 12, 13` | `LOADEN`, `VREF`, `CTRL` | Tie all three together; `C16 = 470 nF 25 V 0603` to `GND`; `R10 = 499 kΩ 0603` to `SS` (latch-off on short) |
| `16` (`ISMON`) | `ISMON` | `C17 = 100 nF 25 V 0603` to `GND` |
| `17` (`PGOOD`) | `PGOOD` | `R30 = 10 kΩ 0603` pull-up to `INTVCC` only (≤6 V max); `R31 = 4.7 kΩ 0603` to `Q_PGOOD` base (`PGOOD` low = OK, high-Z = fault) |
| `18` (`SS`) | `SS` | `C9 = 100 nF 25 V 0603` (~8 ms soft-start) + `R10` (499 kΩ) to `VREF` |
| `19` (`FB`) | `FB` | Feedback divider (§3.3) |
| `20` (`VC`) | `VC` | `R13 = 15 kΩ` + `C25 = 15 nF 0603` series to `GND` + optional DNP `C_VC_HF` (`0603`) in parallel (bench-tune) |
| `21` (`RT`) | `RT` | **`R12 = 174 kΩ` (1%, 0603)** → **250 kHz** |
| `22` (`SYNC/SPRD`) | `INTVCC` | Enables ±15% spread spectrum |
| `23` (`LOADTG`) | NC | Unused |
| `24` (`VOUT`) | `VOUT_REG` | Region detect + `C24 = 1 µF 50 V 0603` |
| `29` (EP) | `GND` | Solid thermal vias to `GND` plane and `B.Cu` thermal copper |

### 3.3 Fail-Safe Voltage-Select Link (`JP1`: OPEN = 12 V, SHORTED = 24 V)
A single **2-pad solder bridge `JP1`** (silkscreen: `OPEN = 12V | SHORT = 24V`) controls **both** the `LT8390` feedback divider and the independent Output OVP divider:
```
V_AUX5 (5.0 V) ──[R_SEL_PU 100k]──┬── SEL_24V_N ──[JP1 solder bridge]── GND
                                  │
                     Q_SEL_INV (BSS84 PFET): S = V_AUX5, G = SEL_24V_N, D = SEL_24V_EN
                                                                              │
                                                                   [R_SEL_PD 100k]── GND
                                                                              │
                                                    ┌─────────────────────────┴─────────────────────────┐
                                                    ▼                                                   ▼
                                       Q_FB_24V (2N7002 NFET)                             Q_OVP_24V (2N7002 NFET)
                                  switches R_FB_BOT2 (9.09k) to GND                   switches R_OVP_BOT2 (17.8k) to GND
```
- **Feedback divider (`VCAM` → `FB` → `GND`):** `R_FB_TOP = 110 kΩ`, `R_FB_BOT1 = 10.0 kΩ`, `R_FB_BOT2 = 9.09 kΩ` (all 1%, 0603).
  - `JP1` **OPEN** (or broken link): `Q_SEL_INV` OFF → `Q_FB_24V` OFF → `V_CAM = 1.00 × (110 + 10) / 10 =` **12.00 V**.
  - `JP1` **SHORTED**: `Q_SEL_INV` ON → `Q_FB_24V` ON → `R_bot = 10k || 9.09k = 4.762 kΩ` → `V_CAM =` **24.10 V**.
- Because `V_AUX5` comes up from the `IN1`/`IN2` diode-OR ~256 ms before `LTC4417` closes the selector PFETs, `SEL_24V_EN` is 100% settled before `LT8390` ever starts.

---

## 4. Subsystem 3 — `TPS54360B` Accessory Buck (`VACC` = 14.3 V, 3 A)

Feeds all three 17 V-max camera accessory ports exclusively (see [ADR-0002](./docs/adr/0002-vacc-exclusive-accessory-wiring.md)):
- **IC (`U3`):** TI **`TPS54360BDDAR`** (HSOIC-8 PowerPAD), `VIN` = `VBUS`.
- **Input bypass:** `2 × 10 µF 50 V X7R 1210` (`CL32B106KBJNNNE`) tight between `U3.VIN` and `D_ACC` anode/`GND`.
- **Switching frequency (`400 kHz`):** `R_RT_ACC = 243 kΩ` (1%, 0603) from `RT/CLK` (pin 4) to `GND`.
- **Enable (`EN`, pin 3):** Leave floating (internal pull-up enables automatically once `VBUS` rises above 4.3 V; `LTC4417` handles the 12.5 V UVLO).
- **Bootstrap (`BOOT`, pin 1 ↔ `SW`, pin 8):** `C_BOOT_ACC = 100 nF 50 V X7R 0603`.
- **Inductor (`L2`):** **`22 µH`** shielded molded power inductor (`FXL1050-220-M`, 5.5 A Irms, 5.3 A Isat, 50 mΩ DCR, 10 × 10 × 5 mm). Place in the **second top corner off the enclosure magnet**.
- **Catch diode (`D_ACC`):** **`SS56` / `B560C`** (60 V, 5 A Schottky, SMC), cathode to `SW`, anode to `GND` right next to `U3`.
- **Feedback divider (`V_REF = 0.800 V`):** `R_ACC_TOP = 169 kΩ` (1%, 0603) from `VACC` to `FB` (pin 5); `R_ACC_BOT = 10.0 kΩ` (1%, 0603) from `FB` to `GND` → **`14.32 V`**.
- **Output capacitors (`VACC`):** `3 × 10 µF 50 V X7R 1210` + `1 × 100 µF 35 V` SMD hybrid-polymer (`GAM35V100M8X10`).
- **Compensation (`COMP`, pin 6 to `GND`):** `R_ACC_COMP = 39.2 kΩ` + `C_ACC_COMP = 15 nF` in series, with `C_ACC_HF = 22 pF` (C0G) in parallel (all 0603; tuned for 120 µF effective `C_OUT`). *(If omitting the 100 µF polymer and running 4× 10 µF ceramics only, change to `12.1 kΩ` / `12 nF` / `68 pF`.)*
- **Output surge clamp (`D_TVS_ACC`):** **`SMBJ15A`** (15 V unidirectional, 600 W SMB, `V_BR = 16.7–18.5 V`) across `VACC` ↔ `GND` right at the `A1` (`VACC`) output terminal (which returns via the single shared output ground port `OutNeg`).
- **Dropout behavior:** Above ~15 V on `VBUS`, `VACC` regulates to 14.3 V; below ~15 V (discharging 14.4 V battery), `TPS54360B`'s integrated BOOT-recharge FET tracks `~VBUS − 0.3 to 0.6 V` cleanly.

---

## 5. Subsystem 4 — `V_AUX5`, Output OVP Latch, Over-Temp Latch & Indicators

### 5.1 Input-OR Auxiliary Rail (`V_AUX5 = 5.0 V`)
- `D_OR1` (`BAV21W`, 250 V SOD-123): `IN2_FUSED` → `V_OR`; `D_OR2` (`BAV21W`): `IN1_FUSED` → `V_OR`.
- `U_LDO` (`TPS7A1650DGNR`, 60 V in, 5.0 V out, 5 µA Iq, HVSSOP-8 EP; alt `LM2936MX-5.0/NOPB`): `IN` (pin 8) & `EN` (pin 5) = `V_OR`, `GND` (pin 4 + EP) = `GND`, `FB/DNC` (pin 2) = **strictly NC** (do not tie to GND or OUT), `PG`/`DELAY`/`NC` (pins 3, 7, 6) = open; bypassed with `1 µF 50 V X7R 0805` in and `4.7 µF 25 V X7R 0805` out → **`V_AUX5` (5.0 V)**.
- `U_REF` (`TL431AIDBZR`, SOT-23-3: Pin 1=Cathode, Pin 2=Ref, Pin 3=Anode — **do not substitute TL432!**): tie Pins 1 & 2 together as `V_REF25` (`2.495 V ±1%`), fed from `V_AUX5` via `R_REF = 1.5 kΩ 0603` (~1.67 mA).

### 5.2 Independent Tracking Output OVP Latch (`U_CMP-A`, `LM2903DR`)
- `U_CMP` (`LM2903DR` / `LM2903BIDR`, SOIC-8, −40 to +125 °C): `VCC = V_AUX5`, `GND = GND`, `100 nF 0603` bypass.
- **Channel A sensing (`+17.5%` trip):**
  - `IN+` (pin 3) = `V_REF25` (2.495 V, inside `LM2903` `0..3.0 V` common-mode range on 5 V).
  - `IN−` (pin 2) = `OVP_SENSE`: `R_OVP_TOP = 100 kΩ` (`VCAM` → `OVP_SENSE`), `R_OVP_BOT1 = 21.5 kΩ` (`OVP_SENSE` → `GND`), `R_OVP_BOT2 = 17.8 kΩ` (`OVP_SENSE` → `Q_OVP_24V` drain), plus `C_OVP_FILT = 100 pF C0G 0603` (`OVP_SENSE` → `GND`).
  - Trip points: **`14.10 V`** (12 V mode, `JP1` open) / **`28.12 V`** (24 V mode, `JP1` shorted).
- **2-Transistor SCR Latch (powered from `V_AUX5` so it holds after `VBUS` collapses!):**
  - `Q_OVP_P` (`BC807-40`, PNP): `E = V_AUX5`, `B = OVP_SCR_A` (pulled up to `V_AUX5` via `47 kΩ`, pulled low by `LM2903 OUT_A` pin 1 via `1.0 kΩ`), `C = OVP_SCR_C`.
  - `Q_OVP_N` (`BC817-40`, NPN): `E = GND`, `B` driven from `OVP_SCR_C` via `4.7 kΩ` (with `10 kΩ` B→E bleed), `C` tied to `OVP_SCR_A` via `1.0 kΩ`.
  - **Input disconnect:** `Q_OVP_EN` (`BC817-40`, NPN): `E = GND`, `B` driven from `OVP_SCR_C` via `4.7 kΩ`, `C` → `U2.EN` (pulls `LTC4417` `EN` < 0.1 V in < 1 µs!).
  - **Fault LED drive:** `Q_OVP_LED` (`BC817-40`, NPN): `E = GND`, `B` driven from `OVP_SCR_C` via `4.7 kΩ`, `C` wire-OR'd with `Q_PGOOD` collector to drive `D_RED_FLT`.

### 5.3 Ratiometric Board Over-Temp Latch (`U_CMP-B`, `LM2903DR`)
- **Channel B sensing (`~85.5 °C` nominal, ±2 °C, zero LDO/battery drift):**
  - `IN−` (pin 6) = `V_AUX5 / 2` (`2.50 V`) via two `10.0 kΩ` (1%, 0603) resistors **plus `C_OTP_REF = 100 nF 50 V X7R 0603` to `GND`** (`τ = 500 µs`).
  - `IN+` (pin 5) = `TH_NODE`: `R_OTP_TOP = 1.43 kΩ` (1%, 0603) from `V_AUX5` to `TH_NODE`; **`TH1` = Murata `NCP18XH103F03RB`** (`10 kΩ` 0603 NTC, `B25/85 = 3434 K`, mounted tight against the `CSD18540Q5B` / `L1` copper!) from `TH_NODE` to `GND`; **`C_TH = 10 nF 50 V X7R 0603`** (`τ = 12.5 µs` — 40× faster than `C_OTP_REF` so `IN+` always leads `IN−` on cold boot and never false-latches!).
  - *(To retune on bench, swap `R_OTP_TOP`: `1.43 kΩ → 85.5 °C`, `1.21 kΩ → 92 °C`, `1.00 kΩ → 98.5 °C`.)*
- **2-Transistor SCR Latch (identical to OVP latch, powered from `V_AUX5`):**
  - `Q_OTP_P` (`BC807-40`) + `Q_OTP_N` (`BC817-40`, with `C_OTP_BLD = 10 nF 0603` across B–E in parallel with `R_OTP_BLD = 10 kΩ` for power-up noise immunity) triggered when `LM2903 OUT_B` (pin 7) pulls LOW at ≥ 85.5 °C.
  - **Converter shutdown:** `Q_OTP_OFF` (`BC817-40`, NPN): `E = GND`, `B` from `OTP_SCR_C` via `4.7 kΩ`, `C` → `U1.EN/UVLO` (forces `EN/UVLO` < 0.1 V, halting `LT8390` until input power is cycled).
  - **Over-temp LED drive:** `Q_OTP_LED` (`BC817-40`, NPN): `E = GND`, `B` from `OTP_SCR_C` via `4.7 kΩ`, `C` → `D_RED_OTP` cathode.

### 5.4 Status Indicators (All 3 LEDs on `F.Cu`)
| LED | Color | Supply & Series R | Behavior |
|---|---|---|---|
| `D_GRN_OUT` | Green (`0805`/`0603`) | `VCAM` → `4.7 kΩ` (`1206`, 0.10 W @ 24 V) → LED → `GND` | ON whenever regulated `VCAM` output is present (~2.1 mA @ 12 V, ~4.6 mA @ 24 V) |
| `D_RED_FLT` | Red (`0805`/`0603`) | `V_AUX5` → `680 Ω` (`0603`, 13 mW) → LED → `Q_PGOOD` / `Q_OVP_LED` collector | ON on `LT8390` `PGOOD` fault (out of regulation / short latch-off) **OR** Output OVP latch (stays lit after `VBUS` opens!) |
| `D_RED_OTP` | Red (`0805`/`0603`) | `V_AUX5` → `680 Ω` (`0603`, 13 mW) → LED → `Q_OTP_LED` collector | ON continuously when board over-temp latch trips until input power is cycled |

---

## 6. PCB Stackup, Placement & Thermal Layout Rules

1. **Outline & Stackup (Item 15):**
   - Full rectangle: **55.0 × 80.0 mm** (`4,400 mm²` — expanded from the earlier `55 × 55 mm + 25 × 25 mm` L-shape by `+750 mm²` in the bottom-left quadrant after removing Left Boss #2 from the enclosure, while remaining clear of the right-side 3-accessory-port overhang zone).
   - **4 layers**, `1.6 mm` total thickness, ENIG finish, **2 oz outer copper (`F.Cu`, `B.Cu`) / 1 oz inner copper**, **solid uninterrupted `GND` plane on `In1.Cu`** (`0.55 mm` edge inset), power routing (`VBUS`, `VCAM`, `VACC`) on `In2.Cu`.
   - **Two-sided placement (169 total: 98 `F.Cu` / 71 `B.Cu`):** All large, switching, power, and user-facing components remain on `F.Cu` (uncluttered for easy routing and assembly): all 6 ICs (`U1`, `U2`, `U3`, `U201–U203`), all 8 power FETs (`Q101–Q104`, `Q201–Q204`), both inductors (`L201`, `L301`), all 4 bulk polymer cans, all 17 `1210` power ceramics, both fuses, all 6 power diodes/TVSs, 9 small-signal/clamp/OR diodes, both `2512` shunts, all 12 SOT-23 transistors, `TH201`, `JP201`, all 3 status LEDs + adjacent LED resistors, 5 critical `U1` switching/bootstrap/Kelvin/HF bypass caps, 7 `U3` local passives, all 6 M3 power ports, and all 4 M3 mounting holes. The remaining **71 low-profile `0603`/`0805` non-switching passives** (23 `U2` support, 16 `U1` control/comp/FB/timing/EN/SS, and 32 Analog/LDO/`TL431`/VSEL/OVP/OTP/PGOOD passives) are placed on `B.Cu` **strictly outside the `30 × 55 mm` magnet footprint** (`≥ 1.50 mm` keepout rule; `1.92 mm` actual minimum courtyard clearance) and clear of `Left Boss #1`, M3 pads/holes, and `U201`'s solder-masked `B.Cu` thermal island, keeping the entire magnet contact zone completely flat for `TPAD1`.
2. **Placement (Item 16 & Enclosure Keepouts):**
   - **Top edge (input side + top-right `VACC` port — 1 input ground port):** `In1Pos` (`J101`, `IN1`), single shared `INPUT_GND` (`J103`, `GND`), `In2Pos` (`J102`, `IN2`), and `A1` (`J106`, `VACC` positioned in the top-right row off the magnet, adjacent to the right-side accessory ports), flanked by `H301`/`H302`, with fuses `F1`/`F2`, `SMBJ33CA` TVSs, and `LTC4417` (`U2`) directly below (`U2`'s 23 non-switching support passives sit on `B.Cu` outside the magnet keepout).
   - **Top corners (strictly off the `30 × 55 mm` magnet footprint!):** `L1`/`L201` (`XAL1010-682MED`, `6.8 µH`) in the top-left corner and `L2`/`L301` (`FXL1050-220-M`, `22 µH`) in the top-right corner.
   - **Middle-right thermal core (100% over the `30 × 55 mm` magnet footprint):** All 8 power MOSFETs (`Q101–Q104` selector PFETs + `Q201–Q204` buck-boost NFETs) plus `U1` (`LT8390`) EP and `U3` (`TPS54360B`) EP sit 100% inside the magnet rectangle (`X = [122.9, 152.9]`, `Y = [65.3, 120.35]`) for maximum bottom-side conduction into the camera body.
   - **Bottom-right & lower-right edge (output side — 1 shared output ground port):** `VCAM` output terminal `OutPos` (`J104`, `VCAM`) and single shared output ground `OutNeg` (`J105`, `GND` — serving both `VCAM` and `VACC` return; extra `A2`/`J107` ground port removed) along the bottom row, with `JP1`/`JP201` (`OPEN = 12V / SHORT = 24V`) and the three `F.Cu` indicator LEDs + series resistors neatly accessible on `F.Cu`.
   - **Bottom-left quadrant (`+750 mm²` expanded area):** Houses the `V_AUX5` LDO (`U201`), `TL431` reference (`U203`), `LM2903` dual comparator (`U202`), OVP/OTP/VSEL SOT-23 transistors, and bottom-left mounting hole `H303` cleanly on `F.Cu`, with their 32 low-profile `0603`/`0805` non-switching support passives tucked onto `B.Cu` outside the magnet keepout.
   - **Keepouts:** No mounting holes, inductors, or `B.Cu` components inside the `30 × 55 mm` magnet zone (`≥ 1.50 mm` clearance for all `B.Cu` passives; `1.92 mm` min); keep `Left Boss #1` clear on the left-mid edge; keep all copper and silkscreen `≥ 0.70 mm` inside `Edge.Cuts`.
3. **Thermal Vias, Exposed ENIG Bottom Padding & Mandatory Insulating Gap Pad (Item 14 & [ADR-0003](./docs/adr/0003-bottom-thermal-gap-pad-over-magnet.md)):**
   - Drop all top stick-on heatsinks (`HS1`, `HS2`).
   - Place **174 thermal vias (`0.3 mm` drill / `0.6 mm` pad)** total:
     - **92 epoxy-filled & capped vias-in-pad (VIPPO):** 72 across the 8 power-FET drain pads (`3 × 3` @ `1.0 mm` pitch per FET) + 8 in `U1` EP (`2 × 4`) + 8 in `U3` EP (`2 × 4`) + 4 in `U201` EP (`2 × 2`, feeding its separate solder-masked `B_THERM_U201_GND` island outside the magnet).
     - **82 `GND` thermal stitching vias** (`2.2 mm` grid) across the open `B.Cu` magnet `GND` thermal pad (`B_THERM_MAGNET_GND`).
   - **Exposed ENIG `B.Cu` thermal padding (`30.0 × 54.2 mm`, matching the `30 × 55 mm` magnet footprint):** Eight live FET drain islands (`0.50 mm` clearance) plus the surrounding `B_THERM_MAGNET_GND` copper pad (bonding `U1` EP, `U3` EP, `J105` `GND`, and the 82 stitching vias while clearing all 8 live FET islands and `J104` `VCAM`) have **11 filled `B.Mask` openings** (8 live FET drain windows + 3 `GND` windows, inset `0.20 mm` inside copper) exposing flat ENIG gold copper directly to `TPAD1` for lower thermal resistance. Every live net (`IN1`/`IN1_FUSED`, `IN2`/`IN2_FUSED`, `VBUS`, `SW1`, `SW2`, `VOUT_REG`, `VCAM`) is isolated from exposed `GND` and adjacent nets by **`≥ 0.90 mm` solder-mask dams**. Keep the `SW1` and `SW2` bottom drain islands compact (matched to the FET drain footprint) to minimize capacitive switching-noise coupling into the magnet.
   - **CRITICAL ELECTRICAL SAFETY — Mandatory Insulating Gap Pad (`TPAD1`):** Because ENIG gold copper on `B.Cu` is **intentionally exposed** at live potentials (`IN1`/`IN1_FUSED`, `IN2`/`IN2_FUSED`, `VBUS`, `SW1`, `SW2`, `VOUT_REG`) alongside the exposed `GND` thermal pad, the **electrically insulating silicone thermal gap pad (`TPAD1`, `1.5–2.0 mm` thick, `3–6 W/m·K`, `≥ 4 kV/mm` dielectric strength)** is **strictly mandatory** whenever the board is mounted or powered over the conductive enclosure magnet (marked on `B.SilkS` with a dashed perimeter and `"TPAD1 30x55mm >=4kV/mm GAP PAD"`). Never operate the PCB against the magnet without `TPAD1`, and never substitute electrically conductive graphite or metallic thermal pads.
4. **High-Current & Kelvin Routing:**
   - Minimize hot-loop areas: `VBUS` caps → `Q6`/`Q4` → `GND`; `SW2` → `Q3`/`Q5` → `VCAM` ceramics; `VBUS` caps → `U3`/`D_ACC` → `GND`.
   - Kelvin-route `R5` (`LSP`/`LSN`) and `R11` (`ISP`/`ISN`) from the inside of the 2512 pads as differential pairs away from `SW1`/`SW2`.
   - Mount `TH1` (`0603` NTC) right beside the `CSD18540Q5B` / `L1` copper, not in an isolated cool corner.

---

## 7. Current KiCad Project Cleanup Checklist (`PCB/` — Read-Only Audit Log)

Before laying out the new revision in KiCad, fix these defects found in the current October 2026 project files:

- [ ] **Fix floating `OutNeg` net** (`priority-mux.kicad_sch`): `OutNeg1` pin 1 currently connects to an isolated net `OutNeg` — tie directly to `GND`.
- [ ] **Delete `HS1` and `HS2`** (`CameraPowerAdapter.kicad_sch` / `.kicad_pcb`): Both 20 × 20 × 10 mm heatsink pads were electrically tied directly to switching nodes `SW2` and `SW1`!
- [ ] **Delete polarized `C6`, `C7` (`2200 µF` electrolytics)** (`priority-mux.kicad_sch`): Placed ahead of the reverse-polarity PFETs — they will blow up if a battery is connected backwards, and oversized bulk capacitance also defeats fast OVP energy limiting.
- [ ] **Replace `Q1`/`Q2` (`IRF7324`, 20 V dual SOIC-8)** with **4× `NVMFS5113PLT1G`** (60 V DFN5) and add the Item 8 slow-start gate network (`1 kΩ`, `10 nF`, `BAT54`, `100 nF` `CVS`).
- [ ] **Replace `Q3–Q6` (`NCEP40T11G`, 40 V)** with **4× `CSD18540Q5B`** (60 V SON 5×6).
- [ ] **Replace `L1` (`10 µH` on 4-pin common-mode choke `Choke_EPCOS_B82722A`)** with **`XAL1010-682MED` (`6.8 µH`)** footprint.
- [ ] **Replace Sheet 3 (`LM2596SX-5.0` + `1N914` SOD-523 + `~VALID1` enable)** with **`TPS54360BDDAR` (`14.3 V, 3 A`)** + `FXL1050-220-M` (`22 µH`) + `SS56` + `SMBJ15A`.
- [ ] **Fix undersized footprints:** `F1`/`F2` (`0805` → `2410` 15 A), `R5`/`R11` (`0603` → `2512` 3 W), `C11–C14` & `C19–C22` (`0603` → `1210` 50 V X7R, and expand output ceramics from 4× to **8×**), `C1`/`C23` (`0603` → SMD hybrid-polymer cans), `R2` (`0201` → ≥ `0603`).
- [ ] **Update `LT8390` values:** `R12` (`226 kΩ` → `174 kΩ` for 250 kHz), `R11` (`12 mΩ` → `10 mΩ` for 10 A CC limit), `R15–R17` → fail-safe `JP1` bridge (§3.3).
- [ ] **Update `LTC4417` pins & dividers:** Connect `EN` (to OVP latch + `100 kΩ` pull-up) and `SHDN` (to `100 kΩ` pull-up); add `R_HYS = 140 kΩ`, new UV (`2.21 MΩ / 191 kΩ`) & OV (`2.21 MΩ / 66.5 kΩ`) dividers, and `100 Ω` + `BZT52C39` pin clamps.
- [ ] **Add missing subsystems:** `SMBJ33CA` input TVSs, `V_AUX5` (`BAV21W` OR + `TPS7A1650`), `LM2903` + `TL431` + OVP/OTP 2-transistor SCR latches, `TH1` NTC, and 3 `F.Cu` LEDs (remove dangling `Q11_B`).
- [x] **Rebuild PCB outline, stackup, two-sided placement & exposed ENIG magnet thermal pad (Pass 4):** `Edge.Cuts` updated to **55.0 × 80.0 mm rectangle**, 4 layers (**2 oz outer / 1 oz inner**, ENIG), de-crowded two-sided placement (**169 footprints total: 98 `F.Cu` / 71 `B.Cu`**, with all switching/power/IC/user-facing parts on `F.Cu` and 71 low-profile `0603`/`0805` non-switching passives on `B.Cu` at `≥ 1.92 mm` outside the `30 × 55 mm` magnet footprint), **174 thermal vias** (**92 VIPPO** + **82 `GND` stitching vias**), **`30.0 × 54.2 mm` exposed ENIG `B.Cu` thermal padding** (11 copper zones total; 11 `B.Mask` openings over 8 live FET drain islands + surrounding `GND` thermal pad separated by `≥ 0.90 mm` solder-mask dams, with `B.SilkS` `TPAD1` outline/warning), all 8 FETs + `U1` EP + `U3` EP 100% over the magnet, and **6 M3 power ports** (1 input GND `J103`, 1 shared output GND `J105`, top-row `J106` off magnet; `J107`/`A2` absent) with **0 DRC violations / 0 errors / 0 warnings** (`0` copper tracks — unrouted handoff ready for manual copper routing).
