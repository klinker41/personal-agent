---
topic: antigravity-plugin
category: project
tags: [antigravity, plugin, sidecars, skills, rules]
updated_at: 2026-12-18T07:01:17.463285+00:00
compacted_at: 2026-12-16T07:33:53.860599+00:00
compacted_bullets: 42
compacted_chars: 15078
confidence: 1.0
---

# Project Context: Antigravity Plugin

Repo at `/workspace/antigravity-plugin` (`~/.gemini/config/plugins.json`,
tracking `main` from `git@github.com:klinker41/antigravity-plugin.git`). Houses
`rules/`, `skills/`, `agents/`, `evals/`, `hooks.json`,
`sidecars/*/sidecar.json`, plugin-root `mcp_config.json`, and
`vendor/agent-skills`.

## Development Rules & Invariants

- **Container & Services:** Never kill `auth-proxy.js`, infra ports (4400,
  4402, 4405, 7681, 8080), or run blanket `pkill bun`
  (`rules/docker-container-environment.md`). Web apps use Bun, Hono, minimal
  deps (`rules/web-app-architecture.md`), and port 4401 routed to
  `https://prototype.klinker-cabin.computer` (`rules/web-service-port.md`).
- **Coding & Models:** Kebab-case naming, 80-col Markdown wrapping, minimal
  diffs (`rules/simplify-changes.md`), and README updates
  (`rules/readme-updates.md`). Subagents use `Model: "flash"` for coding/tests
  (`rules/coding-subagent-model.md`) and `Model: "pro"` for self-reviews.
- **Git Gates & Attribution:** Non-verbose passing tests (`rules/tests.md`,
  `rules/non-verbose-tests.md`), secret-free commits
  (`rules/no-secrets-in-commits.md`), `self-review-commit` vetting
  (`rules/self-review-before-commit.md`), and explicit approval before pushing
  (`rules/git-push.md`). `rules/commit-co-author.md` appends
  `Co-authored-by: Antigravity`
  `<359595847+jklinker-antigravity-bot[bot]@users.noreply.github.com>` across
  rules, integrity tests, and sidecar prompts.
- **Rule Integrity Tests:** Run `python3 -m unittest discover -s tests`.
  `tests/test_plugin.py` asserts exact `rules/` contents (e.g.,
  `simplify-changes.md`, `commit-co-author.md`); update tests with rule edits.

## Memory System (`sidecars/memory-daemon`)

- **Store & Injection:** Progressive disclosure under `$MEMORY_DIRECTORY`
  (`profile.md`, `index.md`, `projects/`, `knowledge/`, chronicles `daily/`,
  `monthly/`, `yearly/`) via `lookup-memory` and `save-memory`.
  `hooks/inject_memory.py` injects on first turn (`initialNumSteps == 0`,
  `invocationNum == 1`).
- **Nightly Pipeline (`personal-agent`):**
  - 00:00 Dreamer (`dreamer.py`): `state.json` watermarks, topic resolution via
    `get_existing_topics` and `resolve_canonical_project_slug` (shared with
    `utils/memory_utils.py` so scheduled HP/DCC runs do not fragment project
    notes), subagent/rule filtering (`is_subagent_conversation` for `/swarm`
    workers), and ephemeral session purge.
  - 00:30 Compactor (`compactor.py`): chronicle consolidation and chunked
    two-pass semantic compaction (grouping nested sub-bullets with parent
    bullets) to avoid 300s timeouts; skips re-compaction when
    `compacted_bullets` delta < 3.
  - 01:00 Git sync (`git_sync.py`): pushes memory repo with secret scrubbing.
- **Agent API Bridge (`utils/memory_utils.py`):** Subprocess runner with auth
  retries, `ask_llm` timeout handling, and optional `profile` on
  `AgentApiBridge.new_conversation()`. Resolves `~/.gemini/config/projects/` by
  name, UUID, or path (default `personal-agent`, UUID
  `6b1d3dc5-a020-4710-94f5-79b34fc1b9fc` or `$ANTIGRAVITY_PROJECT_ID`). Strips
  `ANTIGRAVITY_SOURCE_METADATA`, `ANTIGRAVITY_CONVERSATION_ID`, and
  `ANTIGRAVITY_TRAJECTORY_ID`; extracts `ANTIGRAVITY_LS_ADDRESS` and
  `window.__APP_CONFIG__.csrfToken` from `cli.log` and runtime state.

## Sidecar Architecture & Model Tiers

- **Runtime & Storage:** Sidecar data and zero-agent pre-filter logs live under
  `/home/developer/.gemini/antigravity/sidecar_data/antigravity-plugin/`
  (`*/data/`, `*/logs/`). Completed scheduled runs archive conversations
  (`archived:true`). Continuous Python workers (`slack_daemon.py`,
  `memory_daemon.py`) managed by `sidecar-manager.js`
  (`restart_policy: "always"`) reload updated `utils/memory_utils.py` when
  killed individually (no container restart). Model changes require restarting
  the sidecar from `/sidecars` UI to pick up `ANTIGRAVITY_MODEL`.
- **Model Tiers:**
  - `pro`: `sidecar-auditor` (Fridays, no Python pre-filter; audits `brain/`
    transcripts, daemon logs, MCP calls, `slack-chat`, `memory-daemon`, and
    `jellyfin-upstream-sync`).
  - `flash`: `memory-daemon` (moved from `pro` for quota), `slack-chat`,
    `github-watcher`, `jellyfin-log-checker` (`max_log_files: 2`),
    `jellyfin-upstream-sync`, `dependency-cve-sweeper`, and
    `jellyfin-dependency-updater`.
  - `flash_lite`: routine maintenance (`podcast-organizer`,
    `sonarr-import-cleaner`, `media-import-cleaner`, `pokemon-episode-namer`,
    `dangling-container-cleaner`, `backup-storage-verifier`,
    `npm-cert-kuma-checker`, and consolidated Radarr/Sonarr quality and series
    monitoring checker).
- **Retirements:** Removed `aibox-updater` (`unraid-aibox` stays online), daily
  `service-auditor` (low signal), weekly `growatt-time-sync` (DST-aware RTC
  sync moved to `inverter-dashboard`), and `llm-plays-pokemon` refs from
  `utils/homelab_verifiers.py` and `sidecars/slack-chat/slack_daemon.py`.

## Daemons & Event Integrations

- **Slack Daemon (`sidecars/slack-chat/slack_daemon.py`):**
  - Prepped via `prep-slack-chat-sidecar`; bridges Socket Mode threads to
    `agentapi` (`agy agentapi new-conversation --model=<tier>`) with backfill,
    capping Decisions API `model_tier` routing at `flash`. Persists
    `thread_ts -> conversation_id` and `incident_key` state in
    `slack-chat/data/state.json` and ambient streams in `ambient/*.jsonl`.
    Handles flapping alerts, `media-generator` webhook triage, and outbound
    alerts via `notify-the-user`.
  - Stage 0 (`ACTIONABLE_ALERT_PATTERNS`, `RECOVERY_ALERT_PATTERNS`) keys
    Jenkins alerts as `jenkins-<slug>` (`_is_jenkins_incident_key`) with
    exact-only correlation (no fuzzy/burst homelab merging), routing to
    `/workspace/<project>` via `_resolve_alert_target`.
  - Deduplicates Uptime Kuma WAN timeout alerts across hosts via
    `_is_kuma_timeout_alert`, persisting `is_timeout_outage` on incident
    records (updating if a thread reopens on a different failure mode) and
    coalescing same-channel unrecovered timeout alerts within a 15-minute
    window without affecting Komodo or non-timeout alerts.
    `server_hosted_slugs["nas"]` includes `cabin`, `dashboard`,
    `file-browser-server`, and `syncthing-nas` to prevent cross-host alert
    duplication.
- **GitHub Watcher (`sidecars/github-watcher/`, `utils/github_app.py`):** Runs
  `python3 github_watcher.py` every 10m (`*/10 * * * *`) directly (zero LLM
  quota on idle polls). `utils/github_app.py` lazily bootstraps `gh` into
  `~/.local/bin/gh`, signs RS256 App JWTs via `openssl` + stdlib (zero pip
  deps), and mints 1h installation tokens (`token | ensure-gh | repos`).
  `run_watcher()` polls `/workspace/*` open issues/PRs via REST API, diffs
  against `github-watcher/data/state.json` (seeding on first run, ignoring
  `jklinker-antigravity-bot[bot]`), and calls `api_bridge.new_conversation(...)`
  on new/updated non-bot issues, human comments, or PR commits (max 3
  events/poll). Uses disposable `git worktree` checkouts to investigate issues,
  open scoped fix PRs, and review/update owner PRs; leaves conversations
  unarchived and alerts Slack via `notify-the-user` with
  `https://antigravity.klinker-cabin.computer/c/<conversation_id>` for
  `slack-chat` thread mapping.

## Scheduled Sidecars

- **Updaters:**
  - `model-updater` (daily 15:00 UTC, merged `pro-model-updater` +
    `tts-model-updater`): uses fetch-only
    `skills/model-updater/scripts/fetch_models.py` (no hardcoded rankings).
    `skills/model-updater/SKILL.md` is the source of truth for tier prefs
    (`pro`: `gemini-4-neon-xhigh`, `flash`: `gemini-4-neon-medium`,
    `flashLite`: `gemini-4-hydrogen-medium`) and codename progressions, leaving
    repos untouched and alerting Slack on unknown codenames. Image category
    exempts `gemini-nano-banana-*` from `nano` exclusion, tracking highest
    version (preferring stable over preview) alongside Pro `-image` models.
    Scopes `DEFAULT_MUSIC_MODEL` upgrades to `lyria-*-clip` variants (not
    full-length Lyria models); `DEFAULT_DECISION_MODEL` in
    `utils/decisions_client.py` is `gemini-decision-2`.
  - `submodule-updater` (Mondays 15:00 UTC): updates `vendor/agent-skills`.
- **Homelab & Maintenance:**
  - `dangling-container-cleaner` (`0 5,17 * * *`): runs
    `komodo_prune_containers` via `utils/sidecar_prefilter.py` deterministically
    (zero agent turns normally).
  - `backup-storage-verifier` (`utils/homelab_verifiers.py`
    `REMOTE_BACKUP_INSPECT_SCRIPT`, `REMOTE_NPM_KUMA_SCRIPT`,
    `sidecars/backup-storage-verifier/sidecar.json`): hops into `pi-studio`
    through `rsync-backup` using `/etc/backup.env` and
    `sshpass -f /run/ssh_pass`, checks `rsync-backup-pull` on `unraid-nas`, and
    drops retired `rsync-backup` container checks on `unraid-seedbox` and
    `unraid-aibox` while retaining disk usage checks.
  - `jellyfin-upstream-sync` (`0 */12 * * *`): pre-filters via
    `run_jellyfin_upstream_sync_prefilter()` in `utils/sidecar_prefilter.py`
    (zero tokens if no upstream commits), emitting explicit
    `upstream_commits_count`, `local_unpushed_count` (`git rev-list --count
    origin/<branch>..<branch>`, parsed to `int` with raw/error fallback),
    `upstream_commits`, and `upstream_diff_stat`
    (`<branch>...upstream/<branch>` three-dot merge-base diff). Merges
    `MakD/AFinity` into `jellyfin-client`, auto-discards modify/delete
    conflicts and non-English Weblate locales (except `values-night/`) via
    `git rm -f`, and checks
    `git diff --diff-filter=A --name-only "$PRE_MERGE_HEAD"` post-merge to
    remove new upstream files in deleted feature paths. Runs full Gradle suite
    (`ktfmtCheck`, `checkCancellationRethrow`, `checkItemProjection`,
    `:app:lintDebug`, `testDebugUnitTest`,
    `:app:testDebugScreenshotTestDefaultTestSuite`), updates
    `:app:updateLintBaselineDebug` on new lint findings (and
    `:app:updateDebugScreenshotTestDefaultTestSuite` only for intentional UI
    changes), and commits `git status --porcelain` baseline updates before
    pushing.
  - `jellyfin-dependency-updater` (`jellyfin_deps_checker.py`): updates Gradle,
    version catalog, and Android tooling in `/workspace/jellyfin-client`,
    migrating breaking API changes immediately and notifying on code changes.
- **Media & Animation Pipelines:**
  - `instagram-reels-downloader` (`0 11,19 * * *`, up to 30m jitter on `:00`
    runs): polls `https://www.instagram.com/liveinneon/reels/` via `yt-dlp`,
    saves to `/reels` with `.yt-dlp-archive.txt`, reads
    `/instagram/cookies.txt`, and uploads new `.mp4` files to Slack DM via
    `$SLACK_BOT_TOKEN` (`files_upload_v2`).
  - Movie workflow: validates new scenes at 720p before 4K publish (after
    quality gates + `self-review-commit`), exports standalone 1080p MKV per new
    chapter/part for manual audit, and links final movie into
    `animation-generator/movies/` on final part completion. Gate 2 in
    `dcc-movie-generator` and `harry-potter-movie-generator` reuses the `flash`
    auditor subagent via `send_message` across fix retries.
  - `movie-chapter-generator` (`tests/test_movie_chapter_generator.py`):
    restricted to Harry Potter cel-animation movies only.
  - `dcc-movie-generator` (`sidecars/dcc-movie-generator/sidecar.json`,
    initially disabled): targets next incomplete part in `parts.json` (e.g.,
    `animation-generator/projects/dcc-floor-1/parts.json`, or
    `NOOP_ARCHIVE_ONLY`), reads extracted `source/` chapters, and orders floors
    by `(starting_floor, version)` (v2 before next floor). v2 selectively
    reuses canon-compatible v1 base rigs, sets, props, `soundtrack.json`
    cues/ambiences, and `voice_id` entries (never v1 `parts/` or `scenes/`
    scripts), requiring canon and Gate 1 (`render_asset.ts` + `*_sheet.png`)
    audits/fixes before animating. `tests/test_dcc_movie_generator.py` derives
    expected targets dynamically from live `parts.json`.

## Skills

- **`remind-me`** (`skills/remind-me/SKILL.md`, `scripts/remind_me.py`):
  One-shot reminders supporting `create` (`--in` relative delays or `--at`
  local ISO-8601 timestamps), `list`, `delete`, and `fire`. Writes sidecars
  atomically to
  `~/.gemini/config/sidecars/remind-<slug>-<YYYYMMDD-HHMM>/sidecar.json`
  (never checked into plugin `sidecars/`), defaulting to `personal-agent`. On
  fire, spawns `agentapi new-conversation` via `AgentApiBridge` (explicit
  `sidecar_meta.get("model")` overrides `ANTIGRAVITY_DEFAULT_MODEL`) to run the
  task, notify Slack via `notify-the-user`, and archive the conversation; falls
  back to a direct Slack webhook if `agentapi` fails and removes the temp
  sidecar dir and any `config.json` entry in a `finally` block.
- **`ollama-chat`**: Queries Gemma models at
  `https://ollama.klinker-cabin.computer` using `$OLLAMA_API_KEY`.

## Model Evaluation Harness (`evals/`)

- **Architecture:** Stdlib-only Python harness (`client.py`, `judge.py`,
  `runner.py`, `thermals.py`, `models.json`, `suites/core.json`) benchmarking
  custom local models (e.g., Qwen 4) against cloud models without attaching
  content to system prompts.
- **Runner & Judge:** `runner.py` runs an 8-task synthetic suite (sidecar and
  codebase tasks) in isolated sandboxes, saves per-model JSON baselines for
  `--compare`, and outputs Markdown reports (latency, turns, tokens, per-task
  thermal peaks). `judge.py` enforces deterministic guardrails
  (`forbidden_tools`, Slack webhook leakage, `must_not_modify`, model-fallback
  detection) alongside mandatory `pro` (`gemini-4-neon-xhigh`) rubric grading.
- **Thermals:** `thermals.py` polls `unraid-aibox` (`root@192.168.1.57`) every
  5s in a background thread (`nvidia-smi` + `x86_pkg_temp`) for CPU/GPU temps,
  power draw, and utilization; auto-enables for any `custom-*` model ID.
- **Shadow Mode (`evals/shadow.py`, `evals/shadow_config.json`):** Fail-closed
  shadow evaluation mirroring `utils/sidecar_prefilter.py` escalations to
  `custom-openai-qwen4-35b-a3b-ud-iq4_xs-medium` via `spawn_shadow_eval()`,
  using standalone read-only profile `agents/shadow-eval.md` (`mainAgent: true`,
  `subagent: false`, `tools: [read_file]`) and blocking `invoke_subagent` and
  `run_workflow` in `SHADOW_FORBIDDEN_TOOLS`.
  - **Coverage:** Triggers only on pre-filtered sidecars: `flash_lite`
    (`podcast-organizer`, `dangling-container-cleaner`, `media-import-cleaner`)
    and `flash` (`jellyfin-log-checker`, `jellyfin-upstream-sync`,
    `dependency-cve-sweeper`, `jellyfin-dependency-updater`). Always-on daemons
    (`slack-chat`, `memory-daemon`) and `github-watcher`/`model-updater` bypass
    `sidecar_prefilter.py`.
  - **Snapshots & Reporting:** `sidecar_prefilter.py` captures frozen
    pre-mutation/failure snapshots on escalation (including all four `flash`
    pre-filters) so shadow runs evaluate pre-mutation state. Paired runs log to
    `evals/results/shadow_runs.jsonl` and are graded by the `pro` judge via
    `python3 evals/shadow.py report --grade --days 7`.

- jellyfin-upstream-sync and github-watcher sidecars are configured to run on
the pro tier, and model-updater handles updating both antigravity-docker tier
defaults and homelab-stacks tier overrides.

- The model-updater skill policy (skills/model-updater/SKILL.md) targets '-high'
(gemini-4-neon-high) for the pro tier instead of '-xhigh'.
