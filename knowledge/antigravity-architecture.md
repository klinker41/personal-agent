---
topic: antigravity-architecture
category: knowledge
tags: [knowledge, antigravity, architecture, hooks, plugins, subagents]
updated_at: 2026-12-08T07:03:39.772068+00:00
compacted_at: 2026-12-07T07:37:33.672797+00:00
compacted_bullets: 21
confidence: 0.95
---

# Knowledge: Antigravity Architecture, Storage & Customizations

## Daemon IPC, Cloud Code Protocol & Proxy

- **Daemon IPC & Hub State**: The Web UI communicates with `agy` via
  Connect-RPC and WebSockets. `StreamAgentStateUpdates` emits plain JSON
  step snapshots with incremental thinking text, avoiding binary protobuf
  diff decoding.
- **`SetCloudCodeURL` Parameter**: RPC `SetCloudCodeURL` strictly requires
  `url` (not `cloudCodeUrl`); mismatches leave it empty, crashing the
  session with `Post "/v1internal:loadCodeAssist": unsupported protocol
  scheme ""` and requiring a container restart.
- **Cloud Code Protocol & Translation Proxy**: `agy` calls internal Cloud
  Code endpoints (`/v1internal:streamGenerateContent`,
  `/v1internal:fetchAvailableModels`) over HTTP/2 Protobuf (`JetskiService`
  / `GetChatMessageRequest`). External LLM integration requires a
  bidirectional proxy that translates streaming SSE chunks into
  `{"response": {"candidates": [...]}}` (not Gemini AI Studio schemas) and
  injects missing required tool parameters (e.g., `Overwrite: true` and
  `ArtifactMetadata.UserFacing` for `write_to_file`).

## Model Routing, Tiers & Thinking Effort

- **Built-in Model IDs**: IDs `M500`–`M649` (e.g., `M599`, `M605`) are
  built-in; proxies must route unregistered IDs in this range directly to
  Cloud Code.
- **Tiered Model Overrides**: `fetchAvailableModels` / `GetAvailableModels`
  defines `tieredModelIds` (`pro`, `flash`, `flashLite`; e.g.,
  `gemini-3.8-flash-tiered`, `gemini-3.5-flash-lite`). When
  `translation-proxy.js` rewrites `tieredModelIds`, in-container
  `GetAvailableModels` returns active proxy overrides rather than raw
  upstream defaults unless no candidate ID matches the catalog.
- **Thinking Effort Picker**: The UI collapses Low, Medium, and High
  variants into a second-tier "Thinking effort" picker when
  `fetchAvailableModels` includes `groupedModels` metadata (`displayName`,
  `supportedThinkingLevels` for `low`, `medium`, `high`) alongside
  consistent per-variant `modelId`s in `data.models` and `agentModelSorts`.
- **Unified Stream Execution**: `agy` enforces a single unified stream
  (`thought -> text -> functionCall`) with tools attached nearly every
  turn; split-model routing or fallback delegation bypasses reasoning and
  adds severe latency.

## OAuth Scopes & Telemetry Blocking

- **OAuth Token & Scopes**: Standalone Google OAuth tokens reside at
  `~/.gemini/jetski-standalone-oauth-token` and are limited to
  `cloud-platform`, `aicode`, `cclog`, `experimentsandconfigs`, `openid`,
  `email`, and `profile`. Workspace scopes (`gmail.readonly`,
  `calendar.readonly`) are excluded; Gmail or Calendar API calls return
  `403 Insufficient Permission`.
- **Telemetry Blocking**: Inference (`cloudaicompanion.googleapis.com`,
  `cloudcode-pa.googleapis.com`, `generativelanguage.googleapis.com`) and
  auth (`accounts.google.com`, `oauth2.googleapis.com`) are isolated from
  telemetry domains (`firebaselogging-pa.googleapis.com`,
  `feedback-pa.googleapis.com`, `cloudtrace.googleapis.com`,
  `clouderrorreporting.googleapis.com`), which can be sinkholed to
  `0.0.0.0` in `/etc/hosts` alongside `DO_NOT_TRACK=1` and
  `OTEL_SDK_DISABLED=true`.

## State & Conversation Persistence

- **CLI State**: Antigravity CLI stores state in
  `~/.gemini/antigravity-cli/antigravity_state.pbtxt` and runtime logs in
  `cli.log`. Overwriting `antigravity_state.pbtxt` resets
  `installation_uuid` and schema migration markers, breaking trajectory
  loading.
- **Conversation Storage**: Conversations persist across three paths under
  `~/.gemini/antigravity-cli/`: transcripts/artifacts in `brain/<id>/`,
  SQLite files (`.db`, `-wal`, `-shm`) in `conversations/<id>.db`, and
  sidebar titles in `annotations/<id>.pbtxt` (plus summaries in
  `conversation_summaries.db` and `cache/conversation_metadata.json`). Full
  deletion requires purging all three.

## Customizations, Hooks, Subagents & Security

- **Local Plugins**: Register in `~/.gemini/config/plugins.json` under an
  `entries` array of `{ "path": ... }` objects, with MCP server configs at
  `mcp_config.json` in the plugin root.
- **`PreInvocation` Hooks**: `USER_INPUT` is already recorded at
  `step_index: 0` when the hook fires (`initialNumSteps` is `1` or `2` on
  Turn 1). Checking `invocationNum == 1`, `initialNumSteps <= 2`, and at
  most 1 user input step in `transcript.jsonl` restricts context injection
  to Turn 1.
- **Subagents**: `invoke_subagent` supports `Model` tiers (`pro`, `flash`,
  `flash_lite`, `inherit`); subagent rules should condition model selection
  on subagent invocation rather than mandating delegation.
- **Sandbox & Security Settings**: Includes `enableTerminalSandbox`,
  `autoExecutionPolicy`
  (`CASCADE_COMMANDS_AUTO_EXECUTION_PROCEED_IN_SANDBOX`),
  `nonWorkspaceFileAccessPolicy` (`AGENT_SETTING_POLICY_DENY`), and
  `artifactReviewMode` (`ARTIFACT_REVIEW_MODE_ALWAYS`).
- **Artifact Mermaid Support**: Supports `flowchart`/`graph`,
  `stateDiagram-v2`, `sequenceDiagram`, `classDiagram`, `erDiagram`, and
  `xychart-beta`, but not `gantt`.

## Web UI, Sidebar DOM & Mobile Multiplexing

- **Project Scope**: Active project selection is stored in browser
  `localStorage` per client and must be selected on new devices before
  scoped conversations appear.
- **WebSocket RPC Multiplexing**: Appending `useWebSocket=true` multiplexes
  RPCs over `/connect-websocket`, avoiding browser HTTP/1.1 6-connection
  per-origin stalls from 5+ concurrent streaming RPCs.
- **Mobile Gateway**: Multiplexes conversation streams and list updates
  over a single device WebSocket using per-topic sequence numbers and a
  replay buffer.
- **Foldable Split-Pane Workaround**: When spoofing a desktop
  `navigator.userAgent` on foldables to force split-pane layout, overriding
  `shiftKey = true` during capture-phase `keydown` restores mobile newline
  behavior in Lexical.
- **Sidebar DOM (`sidebarRedesign`)**:
  `[data-testid="sidebar-navigation-items"]` wraps
  `<a data-testid="plugins-button" href="/customizations">Plugins</a>` and
  optional `<div class="contents" data-testid="plugin-nav-items">` inside
  `<div class="group/plugin-row relative flex w-full items-center">`. The
  split-pane DOM uses `[data-testid="sidebar-split"]`,
  `[data-testid="sidebar-sash"]`, and an inner `<div data-split-sized>`
  wrapper that must be styled for sidebar sizing instead of
  `<div class="contents">`.

- Querying GetUserStatus on the local Language Server reports remaining quota
pools and reset times; all Gemini 4 models share a single 5-hour quota pool,
Claude models sit on a separate quota pool, and local models (e.g., qwen4-35b)
consume no cloud quota.
