---
topic: growatt-modbus-rtu
category: knowledge
tags: [knowledge, growatt-modbus-rtu]
updated_at: 2026-12-06T07:02:10.824053+00:00
confidence: 0.95
---

# Knowledge: Growatt-Modbus-Rtu

- On a Growatt SPF 3500 inverter in Lithium mode via Modbus RTU (/dev/ttyUSB0),
SoC thresholds are stored in Holding Registers scaled in 0.1% units (e.g., 500 =
50.0%) and written using Modbus Function Code 0x06.
- Growatt SPF 3500 key Modbus registers: Holding Register 37 is Program 12 (Back
to Utility SoC threshold, bat_low_to_uti), Holding Register 95 is Program 13
(Back to Battery SoC threshold), Holding Register 82 is Program 21 (Low DC
Cut-off SoC threshold), and Input Registers 17 and 18 report battery voltage and
SoC.

- Program 12 on the Growatt inverter maps to Holding Register 37 and stores the
percentage value scaled in tenths of a percent (e.g., 450 = 45.0%, 500 = 50.0%).

- Program 12 on the Growatt inverter maps to Modbus Holding Register 37, where
values are scaled in tenths of a percent (e.g., 520 = 52.0%, 450 = 45.0%).

- Growatt SPF 3500 register map verified on hardware: `Input[1..2]`
(`Vpv1`/`Vpv2`), `Input[3..6]` (`Ppv1`/`Ppv2`), `Holding[37]` Program 12 Back to
Utility SoC (x10 scale, e.g. `500` = `50%`), `Holding[38]` Program 11 Max
Utility Charge Speed in DC amps (e.g. `12 A` DC ≈ `646 W` battery charge / ~5.3
A at 120 V utility plus pass-through load), `Holding[45..50]` RTC clock,
`Holding[95]` Program 13 Back to Battery SoC (x10 scale, e.g. `550` = `55%`),
and `system_status` `10` = AC Charging & Bypass.
- Growatt SPF 3500 MCU post-write settle behavior: the MCU takes ~1 second after
holding-register writes to refresh its readback cache, so immediate reads at
`300ms` return stale values; wait `1200ms` after writes before reading back.
- Protect inverter EEPROM by doing differential holding-register writes
(skipping unchanged registers) and gating automatic RTC syncs behind a `> 60s`
drift threshold; 1-minute polling takes only 4 read-only Modbus frames (< 0.7s)
and should be serialized behind an async mutex on `/dev/ttyUSB0`.
- Schedule interaction with SoC thresholds: Program 12 (Back to Utility SoC)
acts cleanly as a reserve floor during Use Battery (`SBU` + `OSO`) windows,
while a high Program 13 (Back to Battery SoC, e.g. `95%`) can block
partial-charge schedules from returning to battery; verify Program 02 (max total
charge current) separately when adding solar panels.
