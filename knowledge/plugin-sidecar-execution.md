---
topic: plugin-sidecar-execution
category: knowledge
tags: [knowledge, sidecar, python, uv, pip, pep668]
updated_at: 2026-12-11T07:01:19.337684+00:00
compacted_at: 2026-12-06T07:59:45.302867+00:00
compacted_bullets: 14
confidence: 0.95
---

# Knowledge: Plugin Sidecar Execution & Environment Bootstrapping

## Discovery, Lifecycle & Limitations

- **Layout & Auto-Discovery**: Plugin sidecars live at
  `<plugin-folder>/sidecars/<sidecar-name>/sidecar.json` alongside companion
  executables. `SidecarManager` also auto-discovers ephemeral global sidecars
  written to `~/.gemini/config/sidecars/<name>/sidecar.json` with
  `"enabled": true` on the next minute tick. Setting the sidecar directory as
  `cwd` and prepending it to `PATH` lets daemons and scheduled jobs invoke
  local binaries by name or relative path.
- **Startup & Reload**: Sidecar managers must await upstream Language Server
  HTTP readiness and verify a live CSRF token before spawning child daemons to
  prevent unauthenticated startup failures. Daemons with
  `restart_policy: "always"` cache imported modules in memory; killing the
  worker process directly triggers `sidecar-manager.js` to respawn it with
  updated on-disk code without restarting the container.
- **Hub Mode Limitation**: In `agy --hub` mode, `GetServerConfiguration`
  returns `"subclientType": "hub"` with `"sidecars": {}` and disables
  `enable-sidecars` and `scheduled-tasks-v2`, leaving the native Go
  `SidecarManager` uninitialized, returning
  `failed_precondition: sidecar manager not initialized` on `GetSidecars` and
  `SubscribeToSidecars`.

## Environment & Tool Bootstrapping

- **Python (PEP 668)**: In `externally-managed-environment` Debian/Ubuntu
  containers, automated `pip install` outside virtualenvs must pass
  `--break-system-packages`. Inside a running Python process, call
  `importlib.invalidate_caches()` afterward so module finders immediately
  discover new packages without a restart.
- **Standalone CLIs**: Lazily install standalone tools (e.g., `gh`) at startup
  into `/home/developer/.local/bin` (writable without `sudo` and already on
  `$PATH`) to avoid base `antigravity-docker` image rebuilds.

## Scheduled & One-Shot Sidecars (`builtin: schedule`)

- **Cron Format & One-Shot Cleanup**: `SidecarManager.matchesCron` rejects
  `CRON_TZ=` prefixes; use plain 5-field local time (with an explicit runtime
  `--target-year` check for one-shot schedules). Self-deleting one-shot
  sidecars must remove both `~/.gemini/config/sidecars/<name>` and any
  `config.json` entry inside a `finally` block.
- **Direct Scripts & Local Prefiltering**: Executing a script directly (e.g.,
  `python3` or `sidecar_prefilter.py`) instead of `agentapi new-conversation`
  via `sidecar-manager.js` uses zero LLM quota on idle polls, short-circuits
  no-op checks (e.g., 0-commit git-merge checks), and runs deterministic
  maintenance (e.g., pruning dangling containers via MCP) locally, only
  invoking `api_bridge.new_conversation(...)` on actionable events.
- **Headless Agent Runs**: `agentapi new-conversation` prompts in
  `sidecar.json` run cron routines without custom scripts. Requires
  `sidecars.<sidecar-id>.projectId` in `~/.gemini/config/config.json`;
  omitting it causes
  `rpc error: project_id is required when providing project_env_config`.
- **Model Selection & Testing**: Prefer explicit sidecar metadata `model`
  settings over the container-wide `ANTIGRAVITY_DEFAULT_MODEL` fallback.
  `--model=<flash_lite|flash|pro>` applies only to the CLI invocation, leaving
  persisted UI `Model Selection` as `None` so subsequent interactive web UI
  turns fall back to the browser's default picker. Unit tests verifying
  sidecar model configuration must clear `ANTIGRAVITY_DEFAULT_MODEL` from the
  environment.
- **Slack Thread Continuity**: Leaving a scheduled `agentapi` conversation
  unarchived and posting a Slack webhook containing
  `https://antigravity.klinker-cabin.computer/c/<conversation_id>` lets
  `slack-chat` silently record `thread_ts -> conversation_id`, so thread
  replies resume that exact conversation.
- **Log Rotation**: Overnight log-checking sidecars (e.g.,
  `jellyfin-log-checker`) should inspect at least two log files
  (`max_log_files: 2`) so midnight rotation does not hide the previous day's
  entries before early-morning checks run.

## Git Safety in Background Sidecars

- Use disposable `git worktree` checkouts (including detached worktrees for PR
  branches) on active `/workspace/<repo>` clones to avoid colliding with
  uncommitted local workspace state.
- Automated git-merge sidecars must verify both a clean working tree and zero
  unpushed local commits before merging, and record `PRE_MERGE_HEAD` for clean
  rollback if post-merge checks fail.
- Use multiple `-m` flags rather than `\n` escapes for multiline `git commit`
  commands in automated agent prompts or bash snippets.

- After modifying a sidecar's sidecar.json, restart the sidecar in /sidecars so
the scheduler reloads the updated configuration before the next scheduled run.

- Strict read-only shadow evaluation for Antigravity agent profiles can be
enforced at the runtime tool-schema level by configuring `mainAgent: true`,
`subagent: false`, and `tools: [read_file]` in the profile markdown, which
strips shell, file-mutation, MCP, and subagent/workflow tools.
