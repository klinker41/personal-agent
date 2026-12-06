---
topic: home-dashboard-api
category: project
tags: [project, home-dashboard-api]
updated_at: 2026-12-06T07:03:36.115144+00:00
confidence: 0.95
---

# Project: Home-Dashboard-Api

- Python API service (Docker image `jklinker/home-api-server:latest`, default
port 5002) aggregating metrics from Emporia Vue, Airthings sensors, Teslemetry,
and Unraid GraphQL endpoints.
- Configured entirely via environment variables (e.g., `VUE_USERNAME`,
`AIRTHINGS_CLIENT_ID`, `TESLEMETRY_API_KEY`, `UNRAID_*_API_KEY`) and deployed
via Docker Compose.

- Docker image `jklinker/home-api-server:latest` runs `api_server.py` exposed on
port 5002 using exec-form `CMD ["python", "-u", "api_server.py"]`.

- Runs as Docker container `home-api-server` on `unRAID NAS`, serving
`/api/energy`, `/api/air`, `/api/solar`, and `/api/unraid`.
- `get_unraid_notifications` in `api_server.py` catches `RequestException` from
Unraid GraphQL endpoints (such as `unraid-aibox.klinker-cabin.computer/graphql`)
and degrades gracefully by returning `0` for unreachable hosts while continuing
to serve `nas` and `seedbox` notification counts.

- `home-dashboard-api` (`jklinker/home-api-server:latest`) is located at
`/mnt/user/docker/homepage/api` on `unraid-nas` and is not built by Jenkins CI;
any code changes must be manually built and pushed to Docker Hub
(`docker push jklinker/home-api-server:latest`), otherwise Komodo's
`auto_update = true` on `nas-dashboard` will pull the stale image from Docker
Hub and overwrite local container builds.

- The `/api/solar` endpoint
(`https://home-api.klinker-cabin.computer/api/solar`) returns a JSON array where
index 2 contains `{"estes_battery": "<N>%"}`.

- No longer mounts `/dev/ttyUSB0` directly; proxies Growatt SoC
(`GET /api/solar` -> `estes_battery`) and RTC time (`GET /api/growatt/time`) to
`inverter-dashboard`'s bearer-authenticated `/api/internal/soc` and
`/api/internal/time` endpoints over the internal Docker network.

- The /api/solar endpoint in api_server.py invokes get_growatt_battery_soc(),
querying http://inverter-dashboard:4401/api/internal/soc over the Docker network
to return the estes_battery SoC value.
