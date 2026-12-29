# Tracking, latching output OVP opens the input selector via EN

A shorted buck high-side MOSFET on a 32 V input passes 32 V straight through the inductor and the boost high-side MOSFET body diode into a 12 V camera, bypassing LT8390 shutdown; meanwhile, a fixed passive TVS across a 12 V / 24 V switchable rail must stand off >24 V and therefore cannot protect a 12 V camera at 14–15 V. We therefore implement an output OVP circuit whose trip threshold tracks the 12 V / 24 V voltage-select link (+15–20%, ~14.1 V / ~28.1 V), latches until input power is cycled, and pulls the LTC4417 `EN` pin low (~0.7 µs typ / 1.4 µs max gate turn-off, roughly 70× faster than `SHDN` at 50–100 µs) while keeping `VBUS` intermediate capacitance lean so stored charge cannot spike `VCAM` after disconnect.

## Consequences

- `VBUS` (between the LTC4417 selector FETs and LT8390 input) must not carry oversized electrolytic bulk capacitance (e.g., 2200 µF), because energy already downstream of the selector PFETs still dumps into `VCAM` during a shorted-FET fault.
- The LTC4417 slow-start gate-drive Schottky (`DS`) must be oriented to bypass the 1 kΩ series resistor on turn-off (anode to `G1`/`G2`, cathode to FET gate) so OVP disconnect speed is preserved.
- Because `EN` disconnects `VBUS`, an OVP trip cuts power to both `VCAM` and `VACC` until the input is power-cycled.
