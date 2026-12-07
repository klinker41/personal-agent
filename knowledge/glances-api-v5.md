---
topic: glances-api-v5
category: knowledge
tags: [knowledge, glances-api-v5]
updated_at: 2026-12-07T07:04:03.461180+00:00
confidence: 0.95
---

# Knowledge: Glances-Api-V5

- Glances 5.0.0 (nicolargo/glances:latest) removed /api/4/* endpoints in favor
of /api/5/*, causing HTTP 404 errors in gethomepage/homepage widgets configured
with version: 4.
- Glances /api/5/sensors and /api/5/fs wrap list payloads inside {"data": [...]}
instead of returning top-level arrays, breaking Homepage v2.9.1 Glances widget
parsing even after changing widget config to version: 5.
