---
topic: antigravity-plugin
category: project
tags: [antigravity, plugin, sidecars, skills, rules]
updated_at: 2026-12-11T07:33:20.357645+00:00
compacted_at: 2026-12-11T07:33:20.357645+00:00
compacted_bullets: 37
confidence: 1.0
---

# Project Context: Antigravity Plugin

Repository at `/workspace/antigravity-plugin` (configured in
`~/.gemini/config/plugins.json`, tracking `main` from
`git@github.com:klinker41/antigravity-plugin.git`). Houses `rules/`, `skills/`,
`agents/`, `evals/`, lifecycle hooks (`hooks.json`), `sidecars/*/sidecar.json`,
plugin-root `mcp_config.json` (not global), and `vendor/agent-skills`.

## Development Rules & Invariants

- **Container & Services:** Never kill `auth-proxy.js`, infra ports (4400,
  4402, 4405, 7681, 8080), or run blanket `pkill bun`
  (`rules/docker-container-environment.md`). Web apps require Bun, Hono,
  minimal dependencies (`rules/web-app-architecture.md`), and port 4401 routed
  to `https://prototype.klinker-cabin.computer` (`rules/web-service-port.md`).
- **Coding & Models:** Use kebab-case naming, 80-col Markdown wrapping, minimal
  diffs (`rules/simplify-changes.md`), and README updates
  (`rules/readme-updates.md`). Subagents use `Model: "flash"` for coding/tests
  (`rules/coding-subagent-model.md`) and `Model: "pro"` for self-reviews.
- **Git Gates & Attribution:** Tests must pass non-verbosely (`rules/tests.md`,
  `rules/non-verbose-tests.md`). Commits must be secret-free
  (`rules/no-secrets-in-commits.md`), vetted by `self-review-commit`
  (`rules/self-review-before-commit.md`), and never pushed without explicit
  approval (`rules/git-push.md`). `rules/commit-co-author.md` appends
  `Co-authored-by: Antigravity`
  `<359595847+jklinker-antigravity-bot[bot]@users.noreply.github.com>` across
  rules, integrity tests, and sidecar prompts.
- **Rule Integrity Tests:** Run `python3 -m unittest discover -s tests`.
  `tests/test_plugin.py` asserts exact contents of `rules/` files (e.g.,
  `simplify-changes.md`, `commit-co-author.md`), so rule edits require matching
  test updates.

## Memory System (`sidecars/memory-daemon`)

- **Store & Injection:** Progressive disclosure hierarchy under
  `$MEMORY_DIRECTORY` (`profile.md`, `index.md`, `projects/`, `knowledge/`,
  chronicles `daily/`, `monthly/`, `yearly/`) via `lookup-memory` and
  `save-memory`. First-turn injection fires on `initialNumSteps == 0` and
  `invocationNum == 1` (`hooks/inject_memory.py`).
- **Nightly Pipeline (`personal-agent`):**
  - 00:00 Dreamer (`dreamer.py`): watermarks in `state.json`, topic resolution
    via `get_existing_topics` and `resolve_canonical_project_slug` (shared with
    `utils/memory_utils.py`, preventing scheduled HP/DCC movie-generator runs
    from creating fragmented or truncated project notes), subagent/rule
    filtering including `is_subagent_conversation` for `/swarm` workers, and
    ephemeral session purge.
  - 00:30 Compactor (`compactor.py`): chronicle consolidation and chunked
    two-pass semantic compaction (grouping nested sub-bullets with their parent
    bullet) to avoid 300s timeouts on large files; tracks `compacted_bullets`
    deltas to skip re-compaction when fewer than 3 new bullets were added.
  - 01:00 Git sync (`git_sync.py`): pushes memory repo with secret scrubbing.
- **Agent API Bridge (`utils/memory_utils.py`):** Subprocess runner with auth
  retries, fixed `ask_llm` timeout handling, and an optional `profile`
  parameter on `AgentApiBridge.new_conversation()`. Resolves projects in
  `~/.gemini/config/projects/` by name, UUID, or path (defaults to
  `personal-agent`, UUID `6b1d3dc5-a020-4710-94f5-79b34fc1b9fc` or
  `$ANTIGRAVITY_PROJECT_ID`). Strips `ANTIGRAVITY_SOURCE_METADATA`,
  `ANTIGRAVITY_CONVERSATION_ID`, and `ANTIGRAVITY_TRAJECTORY_ID`; extracts
  `ANTIGRAVITY_LS_ADDRESS` and CSRF tokens
  (`window.__APP_CONFIG__.csrfToken`) from `cli.log` and runtime state.

## Sidecar Architecture & Model Tiers

- **Runtime & Storage:** Sidecar data and zero-agent pre-filter logs live under
  `/home/developer/.gemini/antigravity/sidecar_data/antigravity-plugin/`
  (`*/data/`, `*/logs/`). Completed scheduled runs archive conversations
  (`archived:true`). Continuous Python workers (`slack_daemon.py`,
  `memory_daemon.py`) managed by `sidecar-manager.js`
  (`restart_policy: "always"`) reload updated `utils/memory_utils.py` when
  terminated individually, without restarting `antigravity-docker`. Changing a
  sidecar's model requires restarting it from the `/sidecars` UI to pick up the
  updated `ANTIGRAVITY_MODEL`.
- **Model Tiers:**
  - `pro`: `sidecar-auditor` (Fridays, no Python pre-filter; audits `brain/`
    transcripts, daemon logs, MCP calls, `slack-chat`, `memory-daemon`, and
    `jellyfin-upstream-sync`).
  - `flash`: `memory-daemon` (moved from `pro` to conserve Gemini quota),
    `slack-chat`, `github-watcher`, `jellyfin-log-checker`
    (`max_log_files: 2`), `jellyfin-upstream-sync`, `dependency-cve-sweeper`,
    and `jellyfin-dependency-updater`.
  - `flash_lite`: routine maintenance sidecars (`podcast-organizer`,
    `sonarr-import-cleaner`, `media-import-cleaner`, `pokemon-episode-namer`,
    `dangling-container-cleaner`, `backup-storage-verifier`,
    `npm-cert-kuma-checker`, and the consolidated Radarr/Sonarr quality and
    series monitoring checker).
- **Retirements:** Removed `aibox-updater` (`unraid-aibox` now stays online
  permanently), daily `service-auditor` (low signal), weekly
  `growatt-time-sync` (automatic Growatt RTC sync with DST moved into
  `inverter-dashboard`), and `llm-plays-pokemon` references from
  `utils/homelab_verifiers.py` and `sidecars/slack-chat/slack_daemon.py`.

## Daemons & Event Integrations

- **Slack Daemon (`sidecars/slack-chat/slack_daemon.py`):** Prepped via
  `prep-slack-chat-sidecar`; bridges Socket Mode threads to `agentapi`
  (`agy agentapi new-conversation --model=<tier>`) with backfill, capping
  Decisions API `model_tier` routing at `flash`. Persists thread correlation
  (`thread_ts -> conversation_id`) and `incident_key` state in
  `slack-chat/data/state.json` and ambient streams in `ambient/*.jsonl`.
  Handles flapping alert correlation and `media-generator` webhook triage.
  Stage 0 (`ACTIONABLE_ALERT_PATTERNS`, `RECOVERY_ALERT_PATTERNS`) matches
  Jenkins alerts keyed as `jenkins-<slug>` (`_is_jenkins_incident_key`), using
  exact-only correlation (no fuzzy/burst homelab merging) and routing to
  `/workspace/<project>` via `_resolve_alert_target`. Outbound alerts use
  `notify-the-user`.
- **GitHub Watcher (`sidecars/github-watcher/`, `utils/github_app.py`):**
  `sidecar.json` runs `python3 github_watcher.py` directly every 10 minutes
  (`*/10 * * * *`) rather than `agentapi new-conversation`, using zero
  Antigravity/Gemini quota on idle polls. `utils/github_app.py` lazily
  bootstraps `gh` into `~/.local/bin/gh`, signs RS256 GitHub App JWTs via
  `openssl` + stdlib (zero pip deps), and mints 1-hour installation tokens
  (`python3 utils/github_app.py token | ensure-gh | repos`). `run_watcher()`
  polls `/workspace/*` open issues and PRs via the GitHub REST API, diffs
  against `github-watcher/data/state.json` (seeding on first run, ignoring
  `jklinker-antigravity-bot[bot]` to prevent loops), and invokes
  `api_bridge.new_conversation(...)` only on new/updated non-bot issues, human
  comments, or PR commits (capped at 3 events/poll). Uses disposable
  `git worktree` checkouts to investigate issues, open scoped fix PRs, and
  review/update owner-authored PRs; leaves spawned conversations unarchived and
  alerts Slack via `notify-the-user` with
  `https://antigravity.klinker-cabin.computer/c/<conversation_id>` so
  `slack-chat` maps `thread_ts -> conversation_id`.

## Scheduled Sidecars & Skills

- **Updaters:** Daily `model-updater` (15:00 UTC, consolidated from
  `pro-model-updater` and `tts-model-updater`) uses thin fetch-only
  `skills/model-updater/scripts/fetch_models.py` (no hardcoded ranking tables).
  `skills/model-updater/SKILL.md` is the single source of truth for tier
  preferences (`pro`: `gemini-4-neon-xhigh`, `flash`: `gemini-4-neon-medium`,
  `flashLite`: `gemini-4-hydrogen-medium`) and codename progressions, leaving
  repos untouched and alerting Slack on unrecognized codenames; for the Image
  category, it exempts `gemini-nano-banana-*` from the general `nano` exclusion
  and tracks its highest version (preferring stable over preview) alongside
  Pro-tier `-image` models. Weekly `submodule-updater` (Mondays 15:00 UTC)
  updates `vendor/agent-skills`.
- **Homelab & Maintenance:**
  - `dangling-container-cleaner` (`0 5,17 * * *`): runs
    `komodo_prune_containers` via `utils/sidecar_prefilter.py`
    deterministically with zero agent turns during normal operation.
  - `jellyfin-upstream-sync` (`0 */12 * * *`): pre-filters via
    `utils/sidecar_prefilter.py` (`jellyfin-upstream-sync` mode) to merge
    `MakD/AFinity` into `jellyfin-client` with zero LLM tokens when no upstream
    commits exist. Preserves the removal manifest by auto-discarding
    modify/delete conflicts and non-English Weblate locales (excluding
    `values-night/`) via `git rm -f`, and checking
    `git diff --diff-filter=A --name-only "$PRE_MERGE_HEAD"` post-merge to
    remove newly added upstream files inside deleted feature paths. Runs the
    full Gradle suite (`ktfmtCheck`, `checkCancellationRethrow`,
    `checkItemProjection`, `:app:lintDebug`, `testDebugUnitTest`,
    `:app:testDebugScreenshotTestDefaultTestSuite`), updates
    `:app:updateLintBaselineDebug` on new upstream lint findings (and
    `:app:updateDebugScreenshotTestDefaultTestSuite` only for intentional
    upstream UI changes), and commits `git status --porcelain` baseline updates
    before pushing.
  - `jellyfin-dependency-updater` (`jellyfin_deps_checker.py`): updates Gradle,
    version catalog, and Android tooling in `/workspace/jellyfin-client`,
    migrating breaking API changes rather than deferring and notifying the user
    when code changes are made.
- **Media & Animation Pipelines:**
  - `instagram-reels-downloader` (`0 11,19 * * *`, up to 30m random jitter on
    `:00` runs): polls `https://www.instagram.com/liveinneon/reels/` via
    `yt-dlp`, saves videos and `.yt-dlp-archive.txt` in `/reels`, reads
    `/instagram/cookies.txt`, and uploads new `.mp4` files to the user's Slack
    DM via `$SLACK_BOT_TOKEN` and `files_upload_v2`.
  - Animation & movie workflow: validates newly generated scenes at 720p before
    promoting to 4K publish after quality gates and `self-review-commit`,
    exports a standalone 1080p MKV of each newly created chapter or part for
    manual auditing, and links the final movie into
    `animation-generator/movies/` once the final part completes. Gate 2 prompts
    in `dcc-movie-generator` and `harry-potter-movie-generator` reuse the
    `flash` auditor subagent via `send_message` across fix retries rather than
    spawning fresh subagents.
  - `movie-chapter-generator` (`tests/test_movie_chapter_generator.py`):
    restricted to Harry Potter movies only (cel-animation pipeline, avoiding
    other `animation-generator` projects).
  - `dcc-movie-generator` (`sidecars/dcc-movie-generator/sidecar.json`,
    initially disabled): targets next incomplete part in `parts.json` (e.g.,
    `animation-generator/projects/dcc-floor-1/parts.json`, or
    `NOOP_ARCHIVE_ONLY`), reads extracted `source/` chapters per part, and
    orders floor progression by `(starting_floor, version)` so v2 floors run
    before subsequent floors. v2 floors selectively reuse canon-compatible base
    rigs, sets, props, `soundtrack.json` cues/ambiences, and `voice_id` entries
    from v1 (never v1 `parts/` or `scenes/` scripts), requiring explicit canon
    and Gate 1 (`render_asset.ts` + `*_sheet.png`) audits and fixes before
    animating. `tests/test_dcc_movie_generator.py` derives the expected target
    dynamically from live `parts.json`.
- **Skills:**
  - `remind-me` (`skills/remind-me/SKILL.md`, `scripts/remind_me.py`):
    temporary one-shot reminders supporting `create` (`--in` relative delays or
    `--at` local ISO-8601 timestamps), `list`, `delete`, and `fire`. Writes
    sidecars atomically to
    `~/.gemini/config/sidecars/remind-<slug>-<YYYYMMDD-HHMM>/sidecar.json`
    (never checked into plugin `sidecars/`), defaulting to `personal-agent`. On
    fire, spawns `agentapi new-conversation` via `AgentApiBridge` (explicit
    `sidecar_meta.get("model")` overrides `ANTIGRAVITY_DEFAULT_MODEL`) to run
    the task, notify Slack via `notify-the-user`, and archive the conversation;
    falls back to a direct Slack webhook if `agentapi` fails and removes the
    temporary sidecar dir and any `config.json` entry in a `finally` block.
  - `ollama-chat`: queries Gemma models at
    `https://ollama.klinker-cabin.computer` using `$OLLAMA_API_KEY`.

## Model Evaluation Harness (`evals/`)

- **Architecture:** Stdlib-only Python harness (`client.py`, `judge.py`,
  `runner.py`, `thermals.py`, `models.json`, `suites/core.json`) benchmarking
  custom local models (e.g., Qwen 4) against cloud models without attaching
  content to system prompts.
- **Runner & Judge:** `runner.py` executes an 8-task synthetic suite (sidecar
  and codebase tasks) in isolated sandboxes, saves per-model JSON baselines for
  `--compare`, and generates Markdown reports (latency, turns, token usage,
  per-task thermal peaks). `judge.py` enforces deterministic guardrails
  (`forbidden_tools`, Slack webhook leakage, `must_not_modify`, model-fallback
  detection) alongside mandatory `pro` (`gemini-4-neon-xhigh`) rubric grading.
- **Thermals:** `thermals.py` polls `unraid-aibox` (`root@192.168.1.57`) every
  5s in a background thread (`nvidia-smi` + `x86_pkg_temp`) for CPU/GPU temps,
  power draw, and utilization, auto-enabling for any `custom-*` model ID.
- **Shadow Mode (`evals/shadow.py`, `evals/shadow_config.json`):** Fail-closed
  shadow evaluation mirroring `utils/sidecar_prefilter.py` escalations to
  `custom-openai-qwen4-35b-a3b-ud-iq4_xs-medium` via `spawn_shadow_eval()`,
  using the standalone read-only main-agent profile (`agents/shadow-eval.md`:
  `mainAgent: true`, `subagent: false`, `tools: [read_file]`) and enforcing
  `invoke_subagent` and `run_workflow` in `SHADOW_FORBIDDEN_TOOLS`.
  - **Coverage:** Only pre-filtered sidecars trigger shadow runs: `flash_lite`
    (`podcast-organizer`, `dangling-container-cleaner`, `media-import-cleaner`)
    and `flash` (`jellyfin-log-checker`, `jellyfin-upstream-sync`,
    `dependency-cve-sweeper`, `jellyfin-dependency-updater`). Always-on daemons
    (`slack-chat`, `memory-daemon`) and `github-watcher`/`model-updater` bypass
    `sidecar_prefilter.py`.
  - **Snapshots & Reporting:** `utils/sidecar_prefilter.py` captures frozen
    pre-mutation/failure snapshots on escalation (including for the four
    `flash` pre-filters) so shadow runs evaluate pre-mutation state. Paired
    runs are logged to `evals/results/shadow_runs.jsonl` and graded by the
    `pro` judge via `python3 evals/shadow.py report --grade --days 7`.
