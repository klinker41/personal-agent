---
topic: antigravity-plugin
category: project
tags: [antigravity, plugin, sidecars, skills, rules]
updated_at: 2026-12-27T07:01:36.694715+00:00
compacted_at: 2026-12-26T07:33:51.152961+00:00
compacted_bullets: 41
compacted_chars: 16677
confidence: 1.0
---

# Project Context: Antigravity Plugin

Repo `/workspace/antigravity-plugin` (`~/.gemini/config/plugins.json`, `main`,
`git@github.com:klinker41/antigravity-plugin.git`). Houses `rules/`,
`skills/`, `agents/`, `evals/`, `hooks.json`, `sidecars/*/sidecar.json`,
`mcp_config.json`, and `vendor/agent-skills`.

## Development Rules & Invariants

- **Container & Web:** Never kill `auth-proxy.js`, infra ports (4400, 4402,
  4405, 7681, 8080), or run `pkill bun` (`docker-container-environment.md`).
  Web apps use Bun, Hono, and minimal deps (`web-app-architecture.md`) on port
  4401 routed to `https://prototype.klinker-cabin.computer`
  (`web-service-port.md`).
- **Style & Subagents:** Kebab-case naming, 80-col Markdown, minimal diffs
  (`simplify-changes.md`), and README updates (`readme-updates.md`). Subagents
  use `flash` for coding/tests (`coding-subagent-model.md`) and `pro` for
  self-reviews.
- **Git & Tests:** Non-verbose passing tests (`tests.md`,
  `non-verbose-tests.md`), no secrets (`no-secrets-in-commits.md`),
  `self-review-commit` (`self-review-before-commit.md`), explicit approval
  before push (`git-push.md`), and `commit-co-author.md` trailer
  `Co-authored-by: Antigravity`
  `<359595847+jklinker-antigravity-bot[bot]@users.noreply.github.com>`. Run
  `python3 -m unittest discover -s tests`; update `tests/test_plugin.py` when
  editing `rules/`.

## Memory System & API Bridge

- **Store & Hook (`sidecars/memory-daemon`):** `$MEMORY_DIRECTORY`
  (`profile.md`, `index.md`, `projects/`, `knowledge/`, `daily/`, `monthly/`,
  `yearly/`) via `lookup-memory` and `save-memory`. `hooks/inject_memory.py`
  injects on turn 1 (`initialNumSteps == 0`, `invocationNum == 1`).
- **Nightly Pipeline (`personal-agent`):**
  - 00:00 `dreamer.py`: `state.json` watermarks; topic matching via
    `get_existing_topics` and `resolve_canonical_project_slug` (shared with
    `utils/memory_utils.py`); filters subagents/rules
    (`is_subagent_conversation` for `/swarm`); purges ephemeral sessions.
  - 00:30 `compactor.py`: chronicle consolidation and chunked two-pass
    compaction (nested sub-bullets grouped with parents) avoiding 300s
    timeouts; skips when `compacted_bullets` delta < 3.
  - 01:00 `git_sync.py`: scrubs secrets and pushes memory repo.
- **API Bridge & Watcher (`utils/memory_utils.py`):** Subprocess runner with
  auth retries, `ask_llm` timeouts, optional `profile` on
  `AgentApiBridge.new_conversation()`, and `as_user`/`model` on
  `send_message()`. `send_message` retries once if `agy` rejects `--as-user`
  for a non-sidecar caller (keeps `title`, drops `--as-user`/`--model`; no
  retry on other errors). Resolves `~/.gemini/config/projects/` by
  name/UUID/path (default `personal-agent` /
  `6b1d3dc5-a020-4710-94f5-79b34fc1b9fc` or `$ANTIGRAVITY_PROJECT_ID`). Strips
  `ANTIGRAVITY_SOURCE_METADATA`, `ANTIGRAVITY_CONVERSATION_ID`, and
  `ANTIGRAVITY_TRAJECTORY_ID`; reads `ANTIGRAVITY_LS_ADDRESS` and
  `window.__APP_CONFIG__.csrfToken` from `cli.log` and runtime state.
  `TranscriptWatcher` exposes `_sync_transcript_steps`, `get_next_step_index`,
  `_last_terminal_status`, and `was_last_turn_canceled`. Deferred CLI
  self-archiving (`_wait_for_turn_settled_before_archive`) waits for turn
  settle in a detached worker and aborts on `USER_INPUT` or `SYSTEM_MESSAGE`.

## Sidecar Architecture & Model Tiers

- **Runtime & Storage:** Data and zero-agent pre-filter logs live under
  `/home/developer/.gemini/antigravity/sidecar_data/antigravity-plugin/`
  (`<name>/data/`, `<name>/logs/`). Scheduled runs set `archived:true`.
  Always-on workers (`slack_daemon.py`, `memory_daemon.py`) under
  `sidecar-manager.js` (`restart_policy: "always"`) reload
  `utils/memory_utils.py` on individual kill; model changes require a
  `/sidecars` UI restart for `ANTIGRAVITY_MODEL`.
- **Model Tiers:**
  - `pro`: `sidecar-auditor` (Fridays, no pre-filter; audits `brain/`
    transcripts, daemon logs, MCP calls, `slack-chat`, `memory-daemon`,
    `jellyfin-upstream-sync`), `jellyfin-upstream-sync`, `github-watcher`.
  - `flash`: `memory-daemon` (moved from `pro`), `slack-chat`,
    `jellyfin-log-checker` (`max_log_files: 2`), `dependency-cve-sweeper`,
    `jellyfin-dependency-updater`.
  - `flash_lite`: `podcast-organizer`, `sonarr-import-cleaner`,
    `media-import-cleaner`, `pokemon-episode-namer`,
    `dangling-container-cleaner`, `backup-storage-verifier`,
    `npm-cert-kuma-checker`, `media-monitor-checker`.
- **Retired:** `aibox-updater` (`unraid-aibox` stays online), daily
  `service-auditor`, weekly `growatt-time-sync` (DST-aware RTC sync moved to
  `inverter-dashboard`), and `llm-plays-pokemon` refs
  (`utils/homelab_verifiers.py`, `slack_daemon.py`).

## Event Daemons & Watchers

- **`slack-chat` (`sidecars/slack-chat/slack_daemon.py`):** Prepped via
  `prep-slack-chat-sidecar`; bridges Socket Mode threads to
  `agy agentapi new-conversation --model=<tier>` with backfill, capping
  Decisions API `model_tier` at `flash`. Persists `thread_ts -> conversation_id`
  and `incident_key` in `slack-chat/data/state.json`, ambient streams in
  `ambient/*.jsonl`. Handles flapping alerts, `media-generator` webhook
  triage, and outbound `notify-the-user`.
  - **Replies & Recovery:** `RESPOND` calls `send_message` with
    `title="Slack User Reply"` and omits `as_user=True` (`agy --hub` rejects
    `--as-user` for `sidecar-manager.js` workers) and `model=selected_model`
    (also omitted on empty-summary nudges). `was_last_turn_canceled(...)` skips
    nudges on `CANCELED` turns. Checks `is_conversation_archived()` via
    `_get_candidate_app_subdirs("annotations")` to avoid 1200s hangs:
    `CORRELATE_RECOVERY` marks recovered and posts a notice, while `RESPOND`
    and `INVESTIGATE_ALERT` fork into a fresh conversation (keeping `project_id`
    unless rerouted). Isolate webhook-reply tests in
`tests/test_slack_daemon.py`
    from live `.pbtxt` files. Uses `ANTIGRAVITY_CONV_URL_RE`,
    `_recover_parent_thread_binding` with bounded
    `_negative_thread_lookup_cache` for `conversations_replies`, and
    `_get_live_next_step` to refresh `last_step` before replies/recovery.
  - **Alert Routing:** Stage 0 (`ACTIONABLE_ALERT_PATTERNS`,
    `RECOVERY_ALERT_PATTERNS`) keys Jenkins alerts as `jenkins-<slug>`
    (`_is_jenkins_incident_key`, exact-only) to `/workspace/<project>` via
    `_resolve_alert_target`. Kuma WAN timeouts (`_is_kuma_timeout_alert`)
    persist `is_timeout_outage` (updated if reopened on another failure mode)
    and coalesce same-channel unrecovered timeouts within 15m without
    affecting Komodo or non-timeouts. `server_hosted_slugs`: `"nas"` = `cabin`,
    `dashboard`, `file-browser-server`, `syncthing-nas`; `"aibox"` = `basalt`,
    `local-models`.
- **`github-watcher` (`sidecars/github-watcher/github_watcher.py`,
  `utils/github_app.py`):** Runs `*/10 * * * *` (zero LLM quota when idle).
  Lazily bootstraps `gh` into `~/.local/bin/gh`, signs RS256 App JWTs via
  `openssl` + stdlib (no pip deps), and mints 1h tokens
  (`token | ensure-gh | repos`). `run_watcher()` polls `/workspace/*` open
  issues/PRs via REST, diffs `state.json` (seeds first run, skips
  `jklinker-antigravity-bot[bot]`), and spawns up to 3/poll
  `api_bridge.new_conversation(...)` runs in disposable `git worktree`s on
  new/updated non-bot issues, human comments, or PR commits. Leaves runs
  unarchived and alerts Slack with
  `https://antigravity.klinker-cabin.computer/c/<conversation_id>`.
- **`book-watcher` (`sidecars/book-watcher/`):** Hourly sidecar
  (`sidecar.json`, `book_watcher.py`, `tests/test_book_watcher.py`) targeting
  `knowledge-base` (`f0f11d21-81f1-42dc-9f86-a0b55a34c1ca`). Zero LLM quota
  when idle; reuses `slack-chat` for interactive approvals without modifying
  it. Polls read-only `/media/Books-cache`, persists `state.json` (re-seeds on
  corrupt/unseeded state), and uses `shlex.quote` for CLI args (`_file_flags()`,
  `state_path`, `corpus_id`) in generated `mark-status`/`skip-corpus` commands.

## Scheduled Sidecars & Verifiers

- **`model-updater` (daily 15:00 UTC; merged `pro-model-updater` +
  `tts-model-updater`):** Fetch-only
  `skills/model-updater/scripts/fetch_models.py`; updates `antigravity-docker`
  defaults, `homelab-stacks` overrides, and `animation-generator`
  `DEFAULT_IMAGE_MODEL`. `SKILL.md`: `pro`=`gemini-4-neon-high`,
  `flash`=`gemini-4-neon-medium`, `flashLite`=`gemini-4-hydrogen-medium`;
  `hydrogen` < `helium`; Slack alert on unknown codenames. Orchestrator models
  excluded in `antigravity-docker`; in `homelab-stacks`, when `TIER_MODEL_PRO`
  is an orchestrator (no thinking suffix), ranks
  `gemini-pro-orchestrator-<codename>` (bare -> `carbon`) via Pro progression
  and alerts on unknown codenames (`tests/test_model_updater.py`:
  `gemini-pro-orchestrator-neon`, `partial_yaml`). Image exempts
  `gemini-nano-banana-*` (stable over preview + Pro `-image`).
  `DEFAULT_MUSIC_MODEL`: `lyria-*-clip` only. `DEFAULT_DECISION_MODEL`
  (`utils/decisions_client.py`): `gemini-decision-2`.
- **`submodule-updater` (Mondays 15:00 UTC):** Updates `vendor/agent-skills`.
- **`dangling-container-cleaner` (`0 5,17 * * *`):** Runs
  `komodo_prune_containers` via `utils/sidecar_prefilter.py`.
- **Homelab Verifiers (`utils/homelab_verifiers.py`):**
  `REMOTE_BACKUP_INSPECT_SCRIPT` and `REMOTE_NPM_KUMA_SCRIPT` use key-based SSH
  (`-i /tmp/ssh/id_ed25519 -o BatchMode=yes -o StrictHostKeyChecking=yes`
  `-o UserKnownHostsFile=/tmp/ssh/known_hosts`) instead of `sshpass`.
  - `backup-storage-verifier`: reads `latest_report.json`; hops to `pi-studio`
    via `rsync-backup` (`/etc/backup.env`); checks
    `rsync-backup`/`rsync-backup-pull` on `unraid-nas` (`nas-files`),
    `pi-studio-files`, Unraid array health, and disk >85%. Drops retired
    `unraid-seedbox`/`unraid-aibox` checks.
  - `npm-cert-kuma-checker`: writes `latest_report.json`; tracks sorted,
    deduplicated `acknowledged_unmonitored` routes in `state.json` (alerts once
    per new route).
- **`jellyfin-upstream-sync` (`0 */12 * * *`):**
  `run_jellyfin_upstream_sync_prefilter()` emits `upstream_commits_count`,
  `local_unpushed_count` (`int` or raw/error), `upstream_commits`, and
  `upstream_diff_stat` (`<branch>...upstream/<branch>`). Merges `MakD/AFinity`
  into `jellyfin-client`; discards modify/delete conflicts and non-English
  Weblate locales (keeps `values-night/`) via `git rm -f`; strips new files in
  deleted feature paths
  (`git diff --diff-filter=A --name-only "$PRE_MERGE_HEAD"`). Checks:
  `ktfmtCheck`, `checkCancellationRethrow`, `checkItemProjection`,
  `:app:lintDebug`, `testDebugUnitTest`,
  `:app:testDebugScreenshotTestDefaultTestSuite`. Updates
  `:app:updateLintBaselineDebug` (screenshot baselines only for intentional UI
  changes) and commits baselines before push.
- **`jellyfin-dependency-updater` (`jellyfin_deps_checker.py`):** Updates
  Gradle, version catalog, and Android tooling in `/workspace/jellyfin-client`;
  migrates breaking APIs and notifies on code changes.
- **`media-monitor-checker` (Sundays 03:00, `0 3 * * 0`):** Zero-agent
  prefilter in `utils/sidecar_prefilter.py`. Unmonitors ended Sonarr series
  (and applicable Radarr movies) and re-monitors continuing series for drift;
  never deletes finished series.
- **`podcast-organizer` (`utils/sidecar_prefilter.py`):** Rule C track-only
  numbering via `TRACK_ONLY_PODCASTS = ("Harry Potter: The Official Film`
  `Podcast",)` and `_sync_track_only_podcasts()` in
  `run_podcast_organizer_prefilter`. Queries `jellyfin_get_podcast_episodes`
  (`unformatted_only: False`), assigns +1 track numbers chronologically
  (`episode_date` fallback) to episodes missing a positive int `track_number`,
  and preserves verbatim titles (incl. Unicode smart quotes).
  `_resolve_target_disc_and_max()` picks highest numeric disc and its max track
  across `max_track_by_disc` and episodes (fallback: no disc / `none_max`).
  *Harry Potter: The Official Film Podcast*: Disc 1 (tracks 1-18) Film, Disc 2
  (tracks 1+) Series. Aligned with `test_podcast_organizer.py` and
  `test_decisions_integrations.py`.

## Media & Animation Pipelines

- **`instagram-reels-downloader` (`0 11,19 * * *`, <=30m jitter):** `yt-dlp` on
  `https://www.instagram.com/liveinneon/reels/` to `/reels`
  (`.yt-dlp-archive.txt`, `/instagram/cookies.txt`); uploads new `.mp4`s to
  Slack DM via `$SLACK_BOT_TOKEN` (`files_upload_v2`).
- **Schedules (commit `e30ae25`):** `harry-potter-movie-generator` even days
  02:00 (`0 2 2-30/2 * *`), `dcc-movie-generator` odd days 02:00
  (`0 2 */2 * *`), `theory-video-generator` Sundays 05:00 (`0 5 * * 0`, ships
  `"enabled": false`). Temporary hourly bursts use date-bounded crons plus a
  one-shot `remind-*` sidecar in `~/.gemini/config/sidecars/` to auto-revert.
- **Movie Workflow:** Validates scenes at 720p before 4K publish (after quality
  gates + `self-review-commit`), exports 1080p MKV per chapter/part for manual
  audit, generates/inspects/attaches 16:9 MKV cover thumbnails (commit
  `6b04f94`, incl. `dcc-movie-generator` Step 5 + unit tests), and links final
  movie into `animation-generator/movies/`. Gate 2 in `dcc-movie-generator` and
  `harry-potter-movie-generator` reuses the `flash` auditor subagent via
  `send_message` across fix retries.
- **`movie-chapter-generator` (`tests/test_movie_chapter_generator.py`):**
  Harry Potter cel-animation only.
- **`dcc-movie-generator` (initially disabled):** Targets next incomplete part
  in `parts.json` (else `NOOP_ARCHIVE_ONLY`), reads `source/` chapters, and
  orders floors by `(starting_floor, version)` (v2 before next floor). v2
  reuses canon-compatible v1 base rigs, sets, props, `soundtrack.json`, and
  `voice_id` (never v1 `parts/`/`scenes/`); requires canon + Gate 1
  (`render_asset.ts` + `*_sheet.png`) before animating.
  `tests/test_dcc_movie_generator.py` derives targets from `parts.json`.

## Skills & Integrations

- **`remind-me` (`skills/remind-me/SKILL.md`, `scripts/remind_me.py`):**
  One-shot reminders (`create` `--in`/`--at`, `list`, `delete`, `fire`).
  Writes atomically to
  `~/.gemini/config/sidecars/remind-<slug>-<YYYYMMDD-HHMM>/sidecar.json`
  (never plugin `sidecars/`), defaulting to `personal-agent`. On fire, spawns
  `agentapi new-conversation` via `AgentApiBridge` (explicit
  `sidecar_meta.get("model")` overrides `ANTIGRAVITY_DEFAULT_MODEL`), notifies
  Slack via `notify-the-user`, and archives; falls back to direct Slack webhook
  on failure and removes temp dir + `config.json` entry in `finally`.
- **`ollama-chat`:** Queries Gemma models at
  `https://ollama.klinker-cabin.computer` using `$OLLAMA_API_KEY`.
- **`self-review-commit`:** Reviewers visually inspect added/modified images
  via `read_file`, comparing against `HEAD` (`git show HEAD:<path>` to temp
  file); covered by `test_self_review_skill_inspects_screenshot_diffs` in
  `tests/test_plugin.py`.

## Model Evaluation Harness (`evals/`)

- **Core:** Stdlib-only Python (`client.py`, `judge.py`, `runner.py`,
  `thermals.py`, `models.json`, `suites/core.json`) benchmarking local (e.g.,
  Qwen 4) vs. cloud models without attaching content to system prompts.
- **Runner, Judge & Thermals:** `runner.py` runs an 8-task synthetic suite in
  isolated sandboxes, saves JSON baselines for `--compare`, and emits Markdown
  reports (latency, turns, tokens, thermals). `judge.py` enforces deterministic
  guardrails (`forbidden_tools`, Slack webhook leakage, `must_not_modify`,
  model-fallback detection) plus mandatory `pro` (`gemini-4-neon-xhigh`) rubric
  grading. `thermals.py` polls `unraid-aibox` (`root@192.168.1.57`) every 5s
  (`nvidia-smi` + `x86_pkg_temp`) and auto-enables for `custom-*`.
- **Shadow Mode (`evals/shadow.py`, `evals/shadow_config.json`):** Fail-closed,
  mirroring `utils/sidecar_prefilter.py` escalations to
  `custom-openai-qwen4-35b-a3b-ud-iq4_xs-medium` via `spawn_shadow_eval()`,
  using read-only `agents/shadow-eval.md` (`mainAgent: true`, `subagent: false`,
  `tools: [read_file]`) and blocking `invoke_subagent`/`run_workflow` in
  `SHADOW_FORBIDDEN_TOOLS`. Triggers only on pre-filtered sidecars
  (`flash_lite`: `podcast-organizer`, `dangling-container-cleaner`,
  `media-import-cleaner`; `flash`: `jellyfin-log-checker`,
  `jellyfin-upstream-sync`, `dependency-cve-sweeper`,
  `jellyfin-dependency-updater`). Daemons (`slack-chat`, `memory-daemon`),
  `github-watcher`, and `model-updater` bypass `sidecar_prefilter.py`. Captures
  frozen pre-mutation/failure snapshots (incl. all four `flash` pre-filters),
  logs to `evals/results/shadow_runs.jsonl`, and grades via
  `python3 evals/shadow.py report --grade --days 7`.

- Simplified `sidecars/theory-video-generator/sidecar.json` to remove hardcoded
length/runtime bounds and defer to `theory-generator/SKILL.md` and
`build_project.ts` as the single source of truth.

- dcc-movie-generator and harry-potter-movie-generator sidecars (Step 5.2)
require defining and generating a unique variants["part-<NN>"] or
variants["chapter-<NN>"] cover on every run even when thumbnail.json already
exists, enforced by test_dcc_movie_generator.py and
test_harry_potter_movie_generator.py.

- The movie generator sidecars run on alternating every-other-day 2:00 AM cron
schedules: `dcc-movie-generator` uses `0 2 */2 * *` (odd days) and
`harry-potter-movie-generator` uses `0 2 2-30/2 * *` (even days).

- Added always-on rule `rules/compact-sidecars.md` enforcing schedule-free,
one-off sidecar definitions that defer to global rules, project `AGENTS.md`,
skills, and scripts rather than duplicating them, keeping only sidecar-specific
deltas (scope/targets, pre-authorized actions, notify/silence criteria,
archival).
- Simplified all 18 scheduled/prompted `sidecars/*/sidecar.json` definitions
(119,049 to 40,428 bytes, -66.0%) and dynamic prompt builders
(`book_watcher.py`, `github_watcher.py`, `remind_me.py`); `memory-daemon` and
`slack-chat` remained untouched.
- `sidecar-auditor` dynamically discovers `sidecars/*/sidecar.json` instead of
using a hardcoded list and flags `compact-sidecars.md` drift; anti-regression
checks live in `tests/test_plugin.py`.
