# Route all three accessory ports exclusively through VACC (TPS54360B)

Previously the three 17 V-max camera accessory ports were wired directly in parallel with the onboard 14.4 V battery input (`IN1`). Introducing a 24–32 V priority block battery (`IN2`) and the field risk of a miswired 24 V cable plugged into a 4-pin input would destroy 17 V-max accessories or back-feed the accessory buck. We therefore disconnect the three accessory ports from raw `IN1` and feed them exclusively from `VACC` (the `TPS54360B` 14.3 V, 3 A step-down regulator powered by `VBUS`), backed by a 15 V surge TVS across `VACC`.

## Consequences

- Accessories stay powered seamlessly from either `IN2` or `IN1` and are protected against accidental 24–32 V input cables on either port.
- Below ~15 V input (on a discharging 14.4 V battery), `TPS54360B` enters low-dropout tracking (~`VBUS − 0.3 to 0.6 V`) via its integrated BOOT-recharge FET rather than holding 14.3 V strictly.
- All three accessory ports share a combined 3 A (~43 W) current limit.
