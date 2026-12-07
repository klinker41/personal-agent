---
topic: inverter-dashboard
category: project
tags: [project, inverter-dashboard]
updated_at: 2026-12-07T07:02:20.876761+00:00
confidence: 0.95
---

# Project: Inverter-Dashboard

- Standalone Bun + Hono + `bun:sqlite` web dashboard
(`klinker41/inverter-dashboard`, Docker image
`jklinker/inverter-dashboard:latest`) deployed in the `nas-dashboard` stack on
`unraid-nas` (`192.168.1.95`) and exposed at
`https://inverter.klinker-cabin.computer`.
- Owns exclusive `/dev/ttyUSB0` access to the Estes Growatt SPF 3500 inverter
(Lithium mode, Modbus RTU 9600 8N1, slave ID `1`); serializes bus access via an
async mutex in `src/modbus/transport.ts` and `src/modbus/growatt.ts`.
- Polls Input/Holding registers every 60 seconds and stores 1-minute readings
(`battery_soc`, `load_w`, `solar_w`, `utility_w`, `battery_v`, `battery_w`,
`system_status`) in WAL-mode SQLite at `/app/data/inverter.db` (mounted on
`/mnt/user/docker/inverter-dashboard/inverter.db`) with 31-day pruning and `day`
(24h raw), `week` (7d 15m avg), and `month` (30d 1h avg) chart windows.
- Supports per-day `HH:MM` Charge (`OutputConfig=2` UTI First, `ChargeConfig=1`
SNU, `UtiChargeStart/End=0`) vs. Use Battery (`OutputConfig=0` SBU, OSO Solar
Only) schedules, manual overrides, and live hardware controls for Program 12
(Back to Utility SoC), Program 13 (Back to Battery SoC), and Program 11 (Max
Utility Charge Speed in DC amps with live wattage and 120 V utility amp
estimates).
- Checks inverter RTC against `America/Denver` wall-clock time every minute in
`src/scheduler.ts` (`maybeAutoSyncRtc`) and writes an update only when drift
exceeds 60 seconds, automatically handling DST transitions while minimizing
EEPROM wear.
- Exposes unauthenticated `GET /health`, auth-gated dashboard APIs
(`/api/auth/me`, `/api/status`), and bearer-authenticated `/api/internal/soc`
and `/api/internal/time` endpoints over the internal Docker network for
`home-api-server`.
- Currently operated without solar panels connected (solar PV registers are
already polled and plotted so panels will work automatically once installed;
utility charge speed is capped at `12 A` DC and Program 12/13 set to
`50%`/`55%`).

- Exposes GET /api/internal/soc in src/routes.ts on port 4401 over the internal
Docker network for home-api-server (which feeds trmnl-dashboard's Solar card EB
metric).

- Hardware confirmed via USB Modbus registers as Growatt SPF 3500TL LVM-US
(North American 120 V / 60 Hz, 3,500 W, 48 V, UL 1741, firmware 106.04/107.04)
paired with 10 kWh battery capacity and a planned 6x 400 W (2.4 kW) solar array.
- SPF 3500TL LVM-US PV/MPPT limits: 280 V DC max Voc, 120-225 V DC MPPT
operating range, 150 V +/- 10 V DC startup voltage, and 4,500 W max PV array
power (80 A max solar charge); standard 108-half-cell 400 W panels (~37 V Voc /
~31 V Vmp) should be wired 6S rather than 3S2P to stay above the 150 V startup
voltage while remaining under 280 V Voc in cold winter temps.
- Off-grid solar+battery cycling requires no code changes: clearing all Charge
windows with Schedule Active enabled locks the dashboard into All-day Battery
mode (SBU + OSO), using utility only as bypass between Program 12 (Back to
Utility SoC) and Program 13 (Back to Battery SoC) without grid-charging the
battery.
