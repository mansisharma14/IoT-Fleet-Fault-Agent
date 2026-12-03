# TVS Clamp and Heatsink Derating Reference

This document is an additional project-level design reference for the 24 V motor-controller examples. It is not a substitute for the selected component datasheets or a validated safety design.

## TVS clamp / inductive transient guidance
- Nominal supply rail: 24 V DC.
- Treat bus readings below 18.0 V as brownout candidates; confirm the measurement scaling and duration before declaring a fault.
- The IRF540N reference limit in `mosfet_limits.md` is 100 V Vds. Use 85 V as the project warning target for repetitive inductive ringing.
- Select a TVS with a reverse standoff voltage above the maximum normal operating rail, and verify its clamping voltage at the actual surge current remains below the protected MOSFET's design limit.
- Check pulse power, pulse duration, repetition rate, temperature derating, wiring inductance, and the TVS datasheet curve. A TVS part number cannot be selected from nominal voltage alone.

## Heatsink / thermal derating guidance
- Use 85 C as the project maximum junction-temperature threshold, consistent with `mosfet_limits.md`.
- Estimate conduction loss using `P = Id^2 * Rds(on)` and estimate junction temperature using `Tj = Ta + P * Rtheta(total)`. Include switching losses and other heat sources in a real design.
- Use the MOSFET datasheet's Rds(on) at the relevant gate voltage and temperature; do not assume the 25 C typical value applies at elevated temperature.
- The total thermal resistance must include junction-to-case, interface material, heatsink-to-ambient, enclosure airflow, and mounting effects.
- Derate for sealed-enclosure ambient temperature and verify the design by measurement under worst-case load.

## Validation note
The numeric thresholds above are screening limits for this capstone dataset. Final component selection and thermal sign-off require the actual load profile, surge waveform, ambient conditions, layout, and manufacturer datasheets.
