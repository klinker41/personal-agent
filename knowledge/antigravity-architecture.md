---
topic: antigravity-architecture
category: knowledge
tags: [knowledge, antigravity, architecture, hooks, plugins, subagents]
updated_at: 2026-12-25T07:02:10.674966+00:00
compacted_at: 2026-12-22T07:32:39.927580+00:00
compacted_bullets: 28
compacted_chars: 9929
confidence: 0.95
---

# Knowledge: Antigravity Architecture, Storage & Customizations

## Daemon IPC, Cloud Code Protocol & Proxy

- **Daemon IPC & Hub State**: The Web UI talks to `agy` via Connect-RPC and
  WebSockets. `StreamAgentStateUpdates` emits plain JSON step snapshots with
  incremental thinking text, avoiding binary protobuf diff decoding.
- **Hub Bootstrap & CSRF**: `agy --hub` serves `window.__APP_CONFIG__` with an
  empty `csrfToken` and writes the bootstrap token to
  `~/.gemini/antigravity-cli/daemon/hub_<port>.json` (`0600`). Local browsers
  pass `#t=<bootstrapToken>` and exchange it via `POST /auth` for a
  `sessionToken`; otherwise React fails with `Missing LS CSRF token cookie`.
- **`SetCloudCodeURL` Parameter**: Strictly requires `url` (not
  `cloudCodeUrl`); mismatches leave it empty, crashing sessions with
  `Post "/v1internal:loadCodeAssist": unsupported protocol scheme ""` and
  requiring a container restart.
- **Cloud Code Translation Proxy**: `agy` calls internal Cloud Code endpoints
  (`/v1internal:streamGenerateContent`, `/v1internal:fetchAvailableModels`) over
  HTTP/2 Protobuf (`JetskiService` / `GetChatMessageRequest`). External proxies
  must translate SSE chunks into `{"response": {"candidates": [...]}}` (not AI
  Studio schemas) and inject missing required tool parameters (e.g.,
  `Overwrite: true`, `ArtifactMetadata.UserFacing` for `write_to_file`).
- **Streaming `usageMetadata` Transcoding**: OpenAI Chat streams require
  `stream_options: { include_usage: true }` (with a 400/422 retry fallback) and
  deferring `done` until `[DONE]` or stream end to capture trailing
  `choices: []` usage chunks. Anthropic splits usage across `message_start` and
  `message_delta`; OpenAI Responses reports it on `response.completed`.
- **`ConversationService` & Sync Wrappers**: `CreateConversation` requires a
  workspace `projectId` (UUID from `~/.gemini/config/projects/*.json`) to load
  that repo's `.agents/skills/` and sandbox scope. Sync wrappers (e.g.,
  OpenAI-compatible proxies) cannot rely solely on parent `RUN_STATE_IDLE`, as
  parents idle while awaiting background subagents; poll `ListConversations`
  recursively for active descendants and apply a post-completion settle window
  (~8s, reset on `updateTime` changes) for reactive wakeup.

## Model Routing, Tiers & Quotas

- **Built-in Model IDs**: `M500`–`M649` (e.g., `M599`, `M605`) are built-in;
  proxies must route unregistered IDs in this range directly to Cloud Code.
- **Tiered Model Overrides**: `fetchAvailableModels` / `GetAvailableModels`
  defines `tieredModelIds` (`pro`, `flash`, `flashLite`; e.g.,
  `gemini-3.8-flash-tiered`, `gemini-3.5-flash-lite`). When
  `translation-proxy.js` rewrites them, in-container `GetAvailableModels`
  returns active proxy overrides unless no candidate matches the catalog.
- **Model Picker UI & Icons**: Low/Medium/High variants collapse into a
  "Thinking effort" picker when `fetchAvailableModels` includes `groupedModels`
  (`displayName`, `supportedThinkingLevels`) alongside consistent per-variant
  `modelId`s in `data.models` and `agentModelSorts`. Provider icons use
  `iconDetails` (`uri`, `darkUri`), validated by Z1/yyd rules (only `https://`
  without credentials or `data:image/` without whitespace/control chars).
  Custom display names in `clientModelConfigs` and `clientModelSorts` can be
  live-synced via `label` updates in `injectCustomModels()`.
- **Orchestrator Routing & Allowlist**: Web UI Settings and per-turn resolution
  filter Orchestrator candidates against the `orchestrator-model-roles` Mendel
  flag (JSON `orchestrators`/`executors` arrays from `GetMendelFlags`),
  stripping trailing `-(low|medium|high|xhigh|max)` suffixes. Custom
  `orchestratorExecutorModel` in `~/.gemini/config/config.json` is ignored by
  the UI if its base ID is missing from that allowlist. Because custom
  planners/executors are resolved client-side rather than during
  `tieredModelIds.pro` subagent resolution, env vars can only select built-in
  presets.
- **Preset Orchestrator Catalog**: `gemini-pro-orchestrator-neon`
  (`MODEL_PLACEHOLDER_M537`) pairs a Neon xhigh (`thinkingLevel: 100`) planner
  with `gemini-flash-worker-agy` (`MODEL_PLACEHOLDER_M669`, Gemini Helium
  Orchestrator xhigh) via `plan-execute-config`; bare `gemini-pro-orchestrator`
  pairs a Carbon high planner with the same worker. Google updates
  `gemini-flash-worker-agy` transparently server-side (e.g., Hydrogen to
  Helium), while codename-specific planner IDs stay pinned.
- **Unified Stream Execution**: `agy` enforces one unified stream
  (`thought -> text -> functionCall`) with tools attached nearly every turn;
  split-model routing or fallback delegation bypasses reasoning and adds
  severe latency.
- **Quota Pools (`GetUserStatus`)**: Local Language Server `GetUserStatus`
  reports remaining quota pools and reset times. Gemini 4 models share one
  5-hour pool, Claude uses a separate pool, and local models (e.g.,
  `qwen4-35b`) consume no cloud quota.

## OAuth Scopes & Telemetry Blocking

- **OAuth Token & Scopes**: `~/.gemini/jetski-standalone-oauth-token` only
  grants `cloud-platform`, `aicode`, `cclog`, `experimentsandconfigs`,
  `openid`, `email`, and `profile`. Workspace scopes (`gmail.readonly`,
  `calendar.readonly`) are excluded (`403 Insufficient Permission`).
- **Telemetry Blocking**: Inference (`cloudaicompanion.googleapis.com`,
  `cloudcode-pa.googleapis.com`, `generativelanguage.googleapis.com`) and auth
  (`accounts.google.com`, `oauth2.googleapis.com`) are separate from telemetry
  (`firebaselogging-pa.googleapis.com`, `feedback-pa.googleapis.com`,
  `cloudtrace.googleapis.com`, `clouderrorreporting.googleapis.com`), which
  can be sinkholed to `0.0.0.0` in `/etc/hosts` with `DO_NOT_TRACK=1` and
  `OTEL_SDK_DISABLED=true`.

## State & Conversation Persistence

- **CLI State**: `~/.gemini/antigravity-cli/antigravity_state.pbtxt` (logs in
  `cli.log`). Overwriting it resets `installation_uuid` and migration markers,
  breaking trajectory loading.
- **Conversation Storage**: Under `~/.gemini/antigravity-cli/`, data spans
  `brain/<id>/` (transcripts/artifacts), `conversations/<id>.db` (plus `-wal`,
  `-shm`), and `annotations/<id>.pbtxt` (sidebar titles), with summaries in
  `conversation_summaries.db` and `cache/conversation_metadata.json`. Full
  deletion requires purging all three.

## Customizations, Hooks, Subagents & Security

- **Local Plugins**: Register in `~/.gemini/config/plugins.json` under
  `entries` (`{ "path": ... }`), with MCP configs at `mcp_config.json` in the
  plugin root.
- **`PreInvocation` Hooks**: `USER_INPUT` is already at `step_index: 0` when
  the hook fires (`initialNumSteps` is `1` or `2` on Turn 1). Checking
  `invocationNum == 1`, `initialNumSteps <= 2`, and at most 1 user input step
  in `transcript.jsonl` restricts injection to Turn 1.
- **Subagents & Workflows**: `invoke_subagent` and `run_workflow`'s `agent()`
  only accept tier aliases (`inherit`, `flash_lite`, `flash`, `pro`), not
  custom model IDs; target custom models via `ConversationService` HTTP+JSON.
  Default to `Model: 'inherit'` so skills remain model-agnostic, and have rules
  condition model selection on invocation rather than mandating delegation.
- **Read-Only Agent Profiles**: For fail-closed read-only profiles (e.g.,
  shadow evals), use `mainAgent: true, subagent: false` with a restricted
  `tools` list (e.g., `[read_file]`) to strip write/shell/MCP tools without
  `<subagents>` prompt bloat. Since `call_mcp_tool` stripping is
  all-or-nothing, rely on pre-captured state snapshots when MCP is disabled.
- **Sandbox & Security Settings**: `enableTerminalSandbox`,
  `autoExecutionPolicy`
  (`CASCADE_COMMANDS_AUTO_EXECUTION_PROCEED_IN_SANDBOX`),
  `nonWorkspaceFileAccessPolicy` (`AGENT_SETTING_POLICY_DENY`), and
  `artifactReviewMode` (`ARTIFACT_REVIEW_MODE_ALWAYS`).
- **Artifact Mermaid Support**: Supports `flowchart`/`graph`,
  `stateDiagram-v2`, `sequenceDiagram`, `classDiagram`, `erDiagram`, and
  `xychart-beta`, but not `gantt`.

## Web UI, Sidebar DOM & Remote Access

- **Project Scope**: Active project selection lives in browser `localStorage`
  per client and must be selected on new devices to show scoped conversations.
- **WebSocket & Mobile Multiplexing**: `useWebSocket=true` multiplexes RPCs
  over `/connect-websocket`, avoiding browser HTTP/1.1 6-connection stalls from
  5+ concurrent streams. The mobile gateway multiplexes streams and list
  updates over one WebSocket using per-topic sequence numbers and a replay
  buffer.
- **Foldable Split-Pane Workaround**: When spoofing a desktop `userAgent` on
  foldables for split-pane layout, overriding `shiftKey = true` on
  capture-phase `keydown` restores mobile newline behavior in Lexical.
- **Sidebar DOM (`sidebarRedesign`)**:
  `[data-testid="sidebar-navigation-items"]` wraps
  `<a data-testid="plugins-button" href="/customizations">Plugins</a>` and
  optional `<div class="contents" data-testid="plugin-nav-items">` inside
  `<div class="group/plugin-row relative flex w-full items-center">`.
  Split-pane uses `[data-testid="sidebar-split"]`,
  `[data-testid="sidebar-sash"]`, and `<div data-split-sized>` (style that
  wrapper, not `<div class="contents">`).
- **Remote Control & Cloud API**: `agy` 1.6.1+ supports combining
  `--hub --hub-port <port>` with `--remote-control --remote-control-name
  <name>` in one process while still writing `daemon/hub_<port>.json`. Without
  `--remote-control`, `agy` stays disconnected even if `RemoteControlEnabled`
  is `true`. `antigravity.google.com` (also Remote Agents via
  `agy --remote-agent`) offers no public API/OAuth scope to control local
  sessions, though it installs on Android as a PWA with push notifications.
  Google's public cloud API is the Gemini Interactions API
  (`antigravity-preview-09-2026`), running isolated sandboxes billed per
  `GEMINI_API_KEY` token.

- flash_lite subagents run on the local Qwen4-35B-A3B-medium model and
effectively execute scoped parallel JS module authoring (e.g. ~375 LOC in 6-8
turns, 48-70s, ~5.5k-6k output tokens) when a stronger parent
(gemini-4-neon-medium) handles architecture, creative direction, and QA.
