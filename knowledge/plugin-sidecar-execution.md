---
topic: plugin-sidecar-execution
category: knowledge
tags: [knowledge, sidecar, python, uv, pip, pep668]
updated_at: 2026-12-26T07:02:33.414083+00:00
compacted_at: 2026-12-21T07:36:03.161919+00:00
compacted_bullets: 16
compacted_chars: 5198
confidence: 0.95
---

# Knowledge: Plugin Sidecar Execution & Environment Bootstrapping

## Discovery, Lifecycle & Limitations

- **Layout & Auto-Discovery**: Plugin sidecars live at
  `<plugin-folder>/sidecars/<sidecar-name>/sidecar.json` alongside companion
  executables. `SidecarManager` also auto-discovers ephemeral global sidecars
  in `~/.gemini/config/sidecars/<name>/sidecar.json` with `"enabled": true` on
  the next minute tick. Setting the sidecar directory as `cwd` and prepending
  it to `PATH` lets jobs invoke local binaries by name or relative path.
- **Startup & Reload**: Await upstream Language Server HTTP readiness and
  verify a live CSRF token before spawning child daemons to avoid
  unauthenticated failures. `restart_policy: "always"` daemons cache imported
  modules; killing the worker lets `sidecar-manager.js` respawn it with updated
  code without restarting the container. After editing `sidecar.json`, restart
  the sidecar in `/sidecars` so the scheduler reloads the config before the
  next run.
- **Hub Mode Limitation**: In `agy --hub` mode, `GetServerConfiguration`
  returns `"subclientType": "hub"` with `"sidecars": {}` and disables
  `enable-sidecars` and `scheduled-tasks-v2`, leaving the Go `SidecarManager`
  uninitialized (`failed_precondition: sidecar manager not initialized` on
  `GetSidecars` and `SubscribeToSidecars`).

## Environment & Tool Bootstrapping

- **Python (PEP 668)**: In `externally-managed-environment` Debian/Ubuntu
  containers, automated `pip install` outside virtualenvs must pass
  `--break-system-packages`. Call `importlib.invalidate_caches()` afterward in
  running Python processes so finders see new packages without a restart.
- **Standalone CLIs**: Lazily install standalone tools (e.g., `gh`) at startup
  into `/home/developer/.local/bin` (writable without `sudo`, already on
  `$PATH`) to avoid `antigravity-docker` base image rebuilds.

## Scheduled & One-Shot Sidecars (`builtin: schedule`)

- **Cron Format & One-Shot Cleanup**: `SidecarManager.matchesCron` rejects
  `CRON_TZ=` prefixes; use plain 5-field local time (plus a runtime
  `--target-year` check for one-shot jobs). Use `2-30/2` for even-day schedules
  opposite `*/2` odd-day schedules (on 31-day month boundaries, `*/2` fires on
  both the 31st and 1st while `2-30/2` stays strictly even). Self-deleting
  one-shot sidecars must remove both `~/.gemini/config/sidecars/<name>` and any
  `config.json` entry inside a `finally` block.
- **Direct Scripts & Local Prefiltering**: Running scripts directly (e.g.,
  `python3`, `sidecar_prefilter.py`) via `sidecar-manager.js` instead of
  `agentapi new-conversation` uses zero LLM quota on idle polls, short-circuits
  no-ops (e.g., 0-commit git checks), and runs deterministic maintenance (e.g.,
  pruning dangling containers via MCP) locally, calling
  `api_bridge.new_conversation(...)` only on actionable events.
- **Headless Agent Runs**: `agentapi new-conversation` prompts in
  `sidecar.json` run cron routines without custom scripts but require
  `sidecars.<sidecar-id>.projectId` in `~/.gemini/config/config.json` (else
  `rpc error: project_id is required when providing project_env_config`).
- **Model Selection & Testing**: Prefer explicit sidecar metadata `model` over
  `ANTIGRAVITY_DEFAULT_MODEL`. `--model=<flash_lite|flash|pro>` scopes only to
  the CLI call, leaving persisted UI `Model Selection` as `None` (later web UI
  turns use the browser's default picker). Unit tests verifying sidecar model
  config must clear `ANTIGRAVITY_DEFAULT_MODEL` from the environment.
- **Read-Only Shadow Evaluation**: Enforce strict read-only shadow evaluation
  for Antigravity agent profiles at the runtime tool-schema level with
  `mainAgent: true`, `subagent: false`, and `tools: [read_file]` in profile
  markdown, stripping shell, file-mutation, MCP, and subagent/workflow tools.
- **Slack Thread Continuity**: Leaving a scheduled `agentapi` conversation
  unarchived and posting a Slack webhook containing
  `https://antigravity.klinker-cabin.computer/c/<conversation_id>` lets
  `slack-chat` record `thread_ts -> conversation_id` so replies resume it.
- **Archiving Active Conversations**: Archiving the active conversation via the
  Language Server RPC or archive CLI can appear terminated because the process
  exits as it archives; confirm success by checking `archived: true` in both
  the RPC response and the on-disk annotation file.
- **Log Rotation**: Overnight log checkers (e.g., `jellyfin-log-checker`)
  should inspect at least two log files (`max_log_files: 2`) so midnight
  rotation does not hide prior-day entries before early-morning checks run.

## Git Safety in Background Sidecars

- Use disposable `git worktree` checkouts (including detached worktrees for PR
  branches) on active `/workspace/<repo>` clones to avoid colliding with
  uncommitted local workspace state.
- Automated git-merge sidecars must verify a clean working tree and zero
  unpushed local commits before merging, and record `PRE_MERGE_HEAD` for clean
  rollback if post-merge checks fail.
- Use multiple `-m` flags rather than `\n` escapes for multiline `git commit`
  commands in automated agent prompts or bash snippets.

- For temporary sidecar schedule overrides, pair a date-bounded cron expression
as a failsafe with a global one-shot reminder sidecar in
`~/.gemini/config/sidecars/` to automatically restore the baseline schedule.

- When scheduled watcher sidecars emit shell commands (e.g., `mark-status`,
`skip-corpus`) inside agent prompts, quote dynamic flags, paths, and IDs with
`shlex.quote`, and handle corrupt or unseeded `state.json` files by safely
re-seeding.
