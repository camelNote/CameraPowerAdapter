# Camera Power Adapter

Dual-input priority-switched DC/DC power adapter for vintage Arriflex 16mm/35mm motion picture film cameras, housed inside a compact battery-box enclosure with a switchable 12 V / 24 V main camera output and a 14.3 V accessory output.

## Language

### Power Rails

**IN1**:
The secondary (fallback) battery input terminal, typically an onboard 14.4 V brick battery, protected by a 15 A fuse and bidirectional TVS ahead of the priority selector.
_Avoid_: `SecondaryInput` (when referring to the external connector), `V2` (IC pin name only)

**IN2**:
The primary (highest-priority) battery input terminal, typically an external 14.4 V or 24–32 V block battery, preferred whenever valid above its 12.5 V UVLO threshold.
_Avoid_: `PriorityInput` (when referring to the external connector), `V1` (IC pin name only)

**VBUS**:
The selected input power bus at the output of the LTC4417 priority selector (12.5–32 V), feeding both the main buck-boost converter and the accessory step-down converter.
_Avoid_: `VOUT`, `Vmux` (use `VBUS` consistently across schematics and docs)

**VCAM**:
The regulated main camera output rail (12 V or 24 V, up to 10 A limit, 150 W continuous / 190 W peak) delivered at the bottom output edge of the 55 × 80 mm PCB (sharing the single output ground port `OutNeg` with `VACC`).
_Avoid_: `OutPos`, `VOUT`, `VOUT_REG` (reserve `VOUT_REG` only for the internal pre-shunt node if needed)

**VACC**:
The 14.3 V, 3 A step-down accessory output rail fed from `VBUS`, powering 17 V-max camera accessories regardless of whether `IN1` or `IN2` is active.
_Avoid_: `AccessoryBus`, `5V backup`

### Protection & Control

**Selector**:
The LTC4417 prioritized PowerPath controller and its two pairs of back-to-back 60 V P-channel MOSFETs that arbitrate `IN2 > IN1`, block reverse polarity/current, enforce the 12.5 V / ~13.5 V UVLO window, and disconnect the input on OVP.
_Avoid_: `Mux` (when emphasizing its disconnect/protection role), `Diode-OR`

**Output OVP**:
The tracking, latching over-voltage protection circuit that monitors `VCAM` (+15–20% above the selected 12 V or 24 V target) and pulls the Selector `EN` pin low to cut off `VBUS` if a converter power FET fails shorted.
_Avoid_: `Input OV` (that is the LTC4417's own `OV1`/`OV2` input window)

**Over-Temp Latch**:
The board-level NTC + comparator + discrete two-transistor SCR latch that shuts down the main converter on over-temperature and holds until input power is cycled.
_Avoid_: `Thermal shutdown` (that refers to the LT8390's auto-recovering internal die protection)

**Voltage-Select Link**:
The two-terminal board link that sets `VCAM`: open = 12 V (fail-safe default if broken or absent), shorted = 24 V.
_Avoid_: `Trim pot`, `12 V shunt`
