---
topic: plugin-sidecar-execution
category: knowledge
tags: [knowledge, sidecar, python, uv, pip, pep668]
updated_at: 2026-12-29T07:32:46.665694+00:00
compacted_at: 2026-12-29T07:32:46.665694+00:00
compacted_bullets: 16
compacted_chars: 5807
confidence: 0.95
---

# Knowledge: Plugin Sidecar Execution & Environment Bootstrapping

## Discovery, Lifecycle & Limitations

- **Layout & IDs**: Plugin sidecars live at
  `<plugin-folder>/sidecars/<name>/sidecar.json` with companion executables;
  renaming `display_name` preserves the sidecar ID (`antigravity-plugin/<dir>`)
  and `~/.gemini/config/config.json` bindings. `SidecarManager` auto-discovers
  global sidecars in `~/.gemini/config/sidecars/<name>/sidecar.json`
  (`"enabled": true`) on the next minute tick. Setting `cwd` to the sidecar
  directory and prepending it to `PATH` lets jobs invoke local binaries by name.
- **Startup & Reload**: Await upstream Language Server HTTP readiness and a live
  CSRF token before spawning child daemons. `restart_policy: "always"` daemons
  cache imports; kill the worker so `sidecar-manager.js` respawns it with new
  code. Restart the sidecar in `/sidecars` after editing `sidecar.json` so the
  scheduler reloads the config.
- **Hub Mode Limitation**: In `agy --hub` mode, `GetServerConfiguration` returns
  `"subclientType": "hub"` with `"sidecars": {}` and disables `enable-sidecars`
  and `scheduled-tasks-v2`, leaving the Go `SidecarManager` uninitialized
  (`failed_precondition: sidecar manager not initialized` on `GetSidecars` and
  `SubscribeToSidecars`).

## Environment & Tool Bootstrapping

- **Python (PEP 668)**: Pass `--break-system-packages` for automated
  `pip install` outside virtualenvs in `externally-managed-environment`
  Debian/Ubuntu containers, then call `importlib.invalidate_caches()` so running
  Python processes see new packages without a restart.
- **Standalone CLIs**: Install standalone tools (e.g., `gh`) lazily at startup
  into `/home/developer/.local/bin` (writable without `sudo`, on `$PATH`) to
  avoid base image rebuilds.

## Scheduled & One-Shot Sidecars (`builtin: schedule`)

- **Cron & Overrides**: `SidecarManager.matchesCron` rejects `CRON_TZ=`; use
  plain 5-field local time (with a runtime `--target-year` check for one-shots).
  Use `2-30/2` for even-day schedules opposite `*/2` (which fires on both the
  31st and 1st across 31-day boundaries). For temporary schedule overrides, pair
  a date-bounded cron failsafe with a global one-shot reminder sidecar in
  `~/.gemini/config/sidecars/` to restore the baseline schedule.
- **One-Shot Cleanup**: Self-deleting one-shot sidecars must remove both
  `~/.gemini/config/sidecars/<name>` and any `config.json` entry inside a
  `finally` block.
- **Direct Scripts & Polling Cadence**: Run scripts directly (e.g., `python3`,
  `sidecar_prefilter.py`) via `sidecar-manager.js` instead of
  `agentapi new-conversation` to spend zero LLM tokens on idle polls,
  short-circuit no-ops, and run deterministic maintenance (e.g., pruning
  dangling containers via MCP) locally, calling
  `api_bridge.new_conversation(...)` only on actionable events. Frequent crons
  are practical for cheap local/LAN HTTP API polls (e.g., Jellyfin,
  Radarr/Sonarr) that avoid disk spin-up when idle; keep cadence low for
  HDD-spinning checks (e.g., backup verification).
- **Headless Runs & Prompts**: `agentapi new-conversation` requires
  `sidecars.<sidecar-id>.projectId` in `~/.gemini/config/config.json` (else
  `rpc error: project_id is required when providing project_env_config`). Defer
  prompt details to invoked skills, scripts, and project `AGENTS.md` files so
  changes apply without editing `sidecar.json`. In generator sidecars, defer
  `self-review-commit` until final Gate 2 verification returns all PASS to
  avoid premature review churn.
- **Model Selection & Testing**: Prefer explicit sidecar metadata `model` over
  `ANTIGRAVITY_DEFAULT_MODEL`. `--model=<flash_lite|flash|pro>` scopes only to
  the CLI call, leaving persisted UI `Model Selection` as `None` (later web UI
  turns use the browser picker). Clear `ANTIGRAVITY_DEFAULT_MODEL` in unit
  tests verifying sidecar model config.
- **Watcher Robustness**: Quote dynamic flags, paths, and IDs with `shlex.quote`
  when emitting shell commands (e.g., `mark-status`, `skip-corpus`) inside agent
  prompts, and safely re-seed corrupt or unseeded `state.json` files. Overnight
  log checkers (e.g., `jellyfin-log-checker`) should read at least two files
  (`max_log_files: 2`) to survive midnight rotation.
- **Read-Only Shadow Evaluation**: Enforce strict read-only shadow evals at the
  runtime tool-schema level with `mainAgent: true`, `subagent: false`, and
  `tools: [read_file]` in profile markdown, stripping shell, file-mutation, MCP,
  and subagent/workflow tools.
- **Pipeline Hill Climbing**: Pair a zero-token transcript scorecard extractor
  (parsing parent and linked subagent `transcript.jsonl` files) with a
  proposal-only optimizer sidecar that checks recent repo commits before
  proposing at most 1 friction + 1 quality/shift-left change per run.
- **Slack Continuity & Archiving**: Leave scheduled `agentapi` conversations
  unarchived and post
  `https://antigravity.klinker-cabin.computer/c/<conversation_id>` to Slack so
  `slack-chat` maps `thread_ts -> conversation_id` for replies. Archiving the
  active conversation can appear terminated as the process exits; confirm
  `archived: true` in both the RPC response and the on-disk annotation file.

## Git Safety in Background Sidecars

- **Isolation & Rollback**: Use disposable `git worktree` checkouts (detached
  for PR branches) on active `/workspace/<repo>` clones to avoid colliding with
  uncommitted local state. Automated merge sidecars must confirm a clean working
  tree and zero unpushed local commits before merging, and save `PRE_MERGE_HEAD`
  for rollback if post-merge checks fail.
- **Multiline Commits**: Use multiple `-m` flags rather than `\n` escapes for
  multiline `git commit` messages in agent prompts or bash snippets.
