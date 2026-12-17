---
topic: antigravity-architecture
category: knowledge
tags: [knowledge, antigravity, architecture, hooks, plugins, subagents]
updated_at: 2026-12-17T07:01:28.223135+00:00
compacted_at: 2026-12-15T07:32:57.479884+00:00
compacted_bullets: 26
compacted_chars: 9416
confidence: 0.95
---

# Knowledge: Antigravity Architecture, Storage & Customizations

## Daemon IPC, Cloud Code Protocol & Proxy

- **Daemon IPC & Hub State**: The Web UI talks to `agy` via Connect-RPC and
  WebSockets. `StreamAgentStateUpdates` emits plain JSON step snapshots with
  incremental thinking text, avoiding binary protobuf diff decoding.
- **`SetCloudCodeURL` Parameter**: Strictly requires `url` (not
  `cloudCodeUrl`); mismatches leave it empty, crashing sessions with
  `Post "/v1internal:loadCodeAssist": unsupported protocol scheme ""` and
  requiring a container restart.
- **Cloud Code Translation Proxy**: `agy` calls internal Cloud Code endpoints
  (`/v1internal:streamGenerateContent`, `/v1internal:fetchAvailableModels`) over
  HTTP/2 Protobuf (`JetskiService` / `GetChatMessageRequest`). External proxies
  must translate streaming SSE chunks into `{"response": {"candidates": [...]}}`
  (not Gemini AI Studio schemas) and inject missing required tool parameters
  (e.g., `Overwrite: true`, `ArtifactMetadata.UserFacing` for `write_to_file`).
- **Streaming `usageMetadata` Transcoding**: OpenAI Chat streams require
  `stream_options: { include_usage: true }` (with a 400/422 retry fallback) and
  deferring `done` emission until `[DONE]` or stream end to capture trailing
  `choices: []` usage chunks. Anthropic reports usage across `message_start` and
  `message_delta`; OpenAI Responses reports it on `response.completed`.
- **`ConversationService` & Sync Wrappers**: `CreateConversation` requires a
  workspace `projectId` (UUID from `~/.gemini/config/projects/*.json`) to load
  that repo's `.agents/skills/` and sandbox scope. Synchronous wrappers (e.g.,
  OpenAI-compatible proxies) cannot rely solely on the parent's
  `RUN_STATE_IDLE`, as parents go idle while awaiting background subagents; poll
  `ListConversations` recursively for active descendants and apply a
  post-completion settle window (~8s, reset on `updateTime` changes) for
  reactive wakeup.

## Model Routing, Tiers & Quotas

- **Built-in Model IDs**: IDs `M500`–`M649` (e.g., `M599`, `M605`) are
  built-in; proxies must route unregistered IDs in this range directly to Cloud
  Code.
- **Tiered Model Overrides**: `fetchAvailableModels` / `GetAvailableModels`
  defines `tieredModelIds` (`pro`, `flash`, `flashLite`; e.g.,
  `gemini-3.8-flash-tiered`, `gemini-3.5-flash-lite`). When
  `translation-proxy.js` rewrites `tieredModelIds`, in-container
  `GetAvailableModels` returns active proxy overrides rather than raw upstream
  defaults unless no candidate matches the catalog.
- **Thinking Effort Picker**: The UI collapses Low, Medium, and High variants
  into a second-tier "Thinking effort" picker when `fetchAvailableModels`
  includes `groupedModels` (`displayName`, `supportedThinkingLevels` for `low`,
  `medium`, `high`) alongside consistent per-variant `modelId`s in `data.models`
  and `agentModelSorts`.
- **Orchestrator Model Allowlist**: Orchestrator Settings UI and per-turn model
  resolution filter candidates against the `orchestrator-model-roles` Mendel
  flag (JSON `orchestrators`/`executors` arrays from `GetMendelFlags`),
  stripping trailing effort suffixes (`-(low|medium|high|xhigh|max)`) from each
  `modelId`. Setting `orchestratorExecutorModel` in
  `~/.gemini/config/config.json` is ignored by the Web UI if its base ID is
  absent from the Mendel allowlist.
- **Unified Stream Execution**: `agy` enforces a single unified stream
  (`thought -> text -> functionCall`) with tools attached nearly every turn;
  split-model routing or fallback delegation bypasses reasoning and adds severe
  latency.
- **Quota Pools (`GetUserStatus`)**: Querying `GetUserStatus` on the local
  Language Server reports remaining quota pools and reset times. All Gemini 4
  models share one 5-hour quota pool, Claude models use a separate pool, and
  local models (e.g., `qwen4-35b`) consume no cloud quota.

## OAuth Scopes & Telemetry Blocking

- **OAuth Token & Scopes**: Standalone Google OAuth tokens reside at
  `~/.gemini/jetski-standalone-oauth-token` and are limited to `cloud-platform`,
  `aicode`, `cclog`, `experimentsandconfigs`, `openid`, `email`, and `profile`.
  Workspace scopes (`gmail.readonly`, `calendar.readonly`) are excluded; Gmail
  and Calendar API calls return `403 Insufficient Permission`.
- **Telemetry Blocking**: Inference (`cloudaicompanion.googleapis.com`,
  `cloudcode-pa.googleapis.com`, `generativelanguage.googleapis.com`) and auth
  (`accounts.google.com`, `oauth2.googleapis.com`) are isolated from telemetry
  domains (`firebaselogging-pa.googleapis.com`, `feedback-pa.googleapis.com`,
  `cloudtrace.googleapis.com`, `clouderrorreporting.googleapis.com`), which can
  be sinkholed to `0.0.0.0` in `/etc/hosts` alongside `DO_NOT_TRACK=1` and
  `OTEL_SDK_DISABLED=true`.

## State & Conversation Persistence

- **CLI State**: Stored in `~/.gemini/antigravity-cli/antigravity_state.pbtxt`
  with runtime logs in `cli.log`. Overwriting `antigravity_state.pbtxt` resets
  `installation_uuid` and schema migration markers, breaking trajectory loading.
- **Conversation Storage**: Persists under `~/.gemini/antigravity-cli/` across
  three paths: transcripts/artifacts in `brain/<id>/`, SQLite files (`.db`,
  `-wal`, `-shm`) in `conversations/<id>.db`, and sidebar titles in
  `annotations/<id>.pbtxt` (plus summaries in `conversation_summaries.db` and
  `cache/conversation_metadata.json`). Full deletion requires purging all three.

## Customizations, Hooks, Subagents & Security

- **Local Plugins**: Register in `~/.gemini/config/plugins.json` under an
  `entries` array of `{ "path": ... }` objects, with MCP server configs at
  `mcp_config.json` in the plugin root.
- **`PreInvocation` Hooks**: `USER_INPUT` is already recorded at `step_index: 0`
  when the hook fires (`initialNumSteps` is `1` or `2` on Turn 1). Checking
  `invocationNum == 1`, `initialNumSteps <= 2`, and at most 1 user input step in
  `transcript.jsonl` restricts context injection to Turn 1.
- **Subagents & Workflows**: `invoke_subagent` and `run_workflow`'s `agent()`
  only accept tier aliases (`inherit`, `flash_lite`, `flash`, `pro`), not custom
  model IDs; target custom models directly via the `ConversationService`
  HTTP+JSON API. Defaulting subagents to `Model: 'inherit'` keeps orchestration
  skills model-agnostic across custom models, and rules should condition model
  selection on subagent invocation rather than mandating delegation.
- **Read-Only Agent Profiles**: For fail-closed read-only profiles (e.g., shadow
  evaluations), set `mainAgent: true, subagent: false` with a restricted `tools`
  list (e.g., `tools: [read_file]`) instead of `subagent: true`; this strips
  write/shell/MCP tools from the model schema while avoiding `<subagents>`
  system-prompt bloat in normal conversations. Because `call_mcp_tool` stripping
  is all-or-nothing, read-only profiles without MCP access should rely on
  pre-captured state snapshots.
- **Sandbox & Security Settings**: Includes `enableTerminalSandbox`,
  `autoExecutionPolicy`
  (`CASCADE_COMMANDS_AUTO_EXECUTION_PROCEED_IN_SANDBOX`),
  `nonWorkspaceFileAccessPolicy` (`AGENT_SETTING_POLICY_DENY`), and
  `artifactReviewMode` (`ARTIFACT_REVIEW_MODE_ALWAYS`).
- **Artifact Mermaid Support**: Supports `flowchart`/`graph`, `stateDiagram-v2`,
  `sequenceDiagram`, `classDiagram`, `erDiagram`, and `xychart-beta`, but not
  `gantt`.

## Web UI, Sidebar DOM & Remote Access

- **Project Scope**: Active project selection is stored in browser
  `localStorage` per client and must be selected on new devices before scoped
  conversations appear.
- **WebSocket & Mobile Multiplexing**: Appending `useWebSocket=true` multiplexes
  RPCs over `/connect-websocket`, avoiding browser HTTP/1.1 6-connection
  per-origin stalls from 5+ concurrent streaming RPCs. The mobile gateway
  multiplexes conversation streams and list updates over a single device
  WebSocket using per-topic sequence numbers and a replay buffer.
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
  `[data-testid="sidebar-sash"]`, and an inner `<div data-split-sized>` wrapper
  that must be styled for sidebar sizing instead of `<div class="contents">`.
- **Remote Control, Cloud API & PWA**: `antigravity.google.com` (Remote Control
  via `agy --remote-control` / `agy remote-control start` and Remote Agents via
  `agy --remote-agent`) exposes no public REST/WebSocket API or OAuth scope for
  third-party control of local Desktop App or `agy` sessions, though it can be
  installed on Android as a PWA with push notifications when an agent finishes
  or needs input. Google's official public cloud API for Antigravity is the
  Gemini Interactions API (`antigravity-preview-09-2026`), which runs isolated
  Google cloud sandboxes billed per `GEMINI_API_KEY` token rather than mirroring
  or controlling existing local clients.

- Antigravity CLI 1.5.32+ disallows combining --remote-control or
--remote-control-name with --hub.
- In Antigravity CLI 1.5.32+, agy --hub serves window.__APP_CONFIG__ with an
empty csrfToken and writes the bootstrap token to
~/.gemini/antigravity-cli/daemon/hub_<port>.json (0600); local browsers normally
pass #t=<bootstrapToken> and exchange it via POST /auth for a sessionToken,
otherwise React startup fails with 'Missing LS CSRF token cookie'.
