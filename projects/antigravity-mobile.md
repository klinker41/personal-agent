---
topic: antigravity-mobile
category: project
tags: [project, antigravity-mobile]
updated_at: 2026-12-10T07:01:12.692144+00:00
confidence: 0.95
---

# Project: Antigravity-Mobile

- Architecture designed around MVVM and Jetpack Compose with unidirectional data
flow (UDF) using StateFlow and Kotlin Coroutines.
- Data layer uses a pluggable AgentRepository abstracting AgentDataSource
(RemoteAgentDataSource for REST/WebSocket streaming, ready for future
LocalAgentDataSource caching).

- Architecture connects to the container hub via `/gateway/v1` REST endpoints
and `/gateway/v1/stream` multiplexed WebSocket rather than calling the internal
hub directly, omitting push notifications for MVP.

- Decided against building a custom remote-control API into antigravity-docker
to power a native Android app, as Google does not expose a public Remote Control
API for stock Antigravity clients and a custom Docker backend would add
maintenance overhead while locking users into the Docker setup.
