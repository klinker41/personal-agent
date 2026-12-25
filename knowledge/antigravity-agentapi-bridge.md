---
topic: antigravity-agentapi-bridge
category: knowledge
tags: [knowledge, antigravity, agentapi, language-server, transcript-polling]
updated_at: 2026-12-25T07:02:32.909293+00:00
compacted_at: 2026-12-21T07:35:05.622087+00:00
compacted_bullets: 13
compacted_chars: 3439
confidence: 0.95
---

# Knowledge: Antigravity AgentAPI & Language Server Bridge

## CLI Invocation & Model Selection

- When `ANTIGRAVITY_AGENTAPI_EXE` points to `/home/developer/.local/bin/agy`,
  include the `agentapi` subcommand (e.g., `agy agentapi new-conversation`).
- `ConversationService/CreateConversation` lacks a `profile` field; launch
  custom main-agent profiles via
  `agy agentapi new-conversation --profile=<name> --model=<model>`.
- `new-conversation` accepts `--model=<flash_lite|flash|pro>` tier keywords
  only; explicit IDs like `argon` fail with
  `no available models found for tier <name>`. Upstream `TieredModelConfig`
  maps `pro` to `gemini-3.8-flash-tiered` (`MODEL_PLACEHOLDER_M322`), which the
  translation proxy rewrites to Gemini 4 Argon (`MODEL_PLACEHOLDER_M417` /
  `MODEL_PLACEHOLDER_M418`).
- `--as-user` on `AgentApiBridge.send_message` is restricted to native `agy`
  sidecars and rejected when spawned by `antigravity-docker`'s
  `sidecar-manager.js` in `--hub` mode. `slack-chat` uses standard
  `agentapi send-message --title="Slack User Reply"` (with automatic fallback
  in `AgentApiBridge.send_message` if `--as-user` is rejected), and deferred
  self-archiving aborts on `USER_INPUT` or `SYSTEM_MESSAGE`.

## Environment, Port & CSRF Discovery

- Background daemons and subprocess bridges must inject
  `ANTIGRAVITY_LS_ADDRESS` (`127.0.0.1:<PORT>`), `ANTIGRAVITY_CSRF_TOKEN`, and
  a valid workspace UUID in `PROJECT_ID` / `ANTIGRAVITY_PROJECT_ID` (from
  `~/.gemini/config/projects/<UUID>.json`). Empty/raw names or mismatched UUIDs
  cause `project_id is required` or `PermissionDenied` errors.
- Clear ambient conversation metadata (`ANTIGRAVITY_SOURCE_METADATA`,
  `ANTIGRAVITY_CONVERSATION_ID`, `ANTIGRAVITY_TRAJECTORY_ID`) before invoking
  across workspaces to avoid context and source-project mismatch errors.
- `agy --remote-control --hub-port <port>` binds the hub/LS to a fixed port
  (e.g., `4402`). Because CSRF tokens and dynamic ports rotate on restart,
  `AgentApiBridge` checks socket liveness, reads active values from
  `ls_address`, `cli.log`, or `~/.gemini/antigravity/sidecar_data/`, and on
  `Unauthenticated (invalid CSRF token)` retries after extracting
  `window.__APP_CONFIG__.csrfToken` from `http://127.0.0.1:4402/`.

## Transcript Polling & Timeouts

- Monitor `agentapi` runs by polling `transcript.jsonl` for completed
  `PLANNER_RESPONSE` entries using byte offsets for incremental delta reads
  (avoiding `O(N^2)` full-file re-reads).
- `TranscriptWatcher.wait_for_completion` must exit promptly on
  `status == "CANCELED"` to avoid hanging until timeout while holding locks.
- `extract_latest_response` must invalidate earlier `PLANNER_RESPONSE` entries
  upon subsequent `USER_INPUT` or `SYSTEM_MESSAGE` steps.
- The hardcoded `120.0s` timeout in `AgentApiBridge._wait_for_response` is too
  short for `pro`-model semantic compaction (`167s-245s`) and large-transcript
  dreaming synthesis (`~128s+`); timing out mid-stream prematurely deletes the
  ephemeral `brain/` folder.

## Conversation Lifecycle & Archiving

- `agentapi new-conversation` creates persistent directories under
  `~/.gemini/antigravity-cli/brain/<uuid>` that appear as normal conversations
  unless archived or deleted. Sub-agent transcripts are detectable via routing
  headers such as `Message from Root Agent`.
- Synchronous self-archiving (`archived:true` via
  `memory_utils.py --archive-conversation <cid>`) cancels the in-flight
  `run_command` step and can trigger self-cancel retry loops. Defer it to a
  detached background worker that waits for the turn to settle and aborts on
  new `USER_INPUT` or `SYSTEM_MESSAGE`.

- When `agy` runs in `--hub` mode (with its native Go sidecar manager
uninitialized), external daemons spawned by `antigravity-docker`'s Bun
`sidecar-manager.js` are rejected by `agy agentapi send-message --as-user` with:
`--as-user can only be used by a sidecar, such as a scheduled automation`.
- Standard `agy agentapi send-message` (without `--as-user`) delivers messages
as `SYSTEM_MESSAGE` rather than `USER_INPUT`, so turn-settling or self-archive
logic watching for follow-up replies must check for both `USER_INPUT` and
`SYSTEM_MESSAGE`.
