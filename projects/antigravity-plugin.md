---
topic: antigravity-plugin
category: project
tags: [antigravity, plugin, sidecars, skills, rules]
updated_at: 2027-01-02T07:33:18.061866+00:00
compacted_at: 2027-01-02T07:33:18.061866+00:00
compacted_bullets: 39
compacted_chars: 18397
confidence: 1.0
---

# Project Context: Antigravity Plugin

Repo `/workspace/antigravity-plugin` (`~/.gemini/config/plugins.json`, `main`,
`git@github.com:klinker41/antigravity-plugin.git`). Houses `rules/`, `skills/`,
`agents/`, `evals/`, `hooks.json`, `sidecars/*/sidecar.json`,
`mcp_config.json`, and `vendor/agent-skills`.

## Development Rules & Invariants

- **Container & Web:** Never kill `auth-proxy.js`, infra ports (4400, 4402,
  4405, 7681, 8080), or run `pkill bun` (`docker-container-environment.md`).
  Web apps use Bun, Hono, and minimal deps (`web-app-architecture.md`) on port
  4401 (`https://prototype.klinker-cabin.computer`, `web-service-port.md`).
- **Style & Subagents:** Kebab-case names, 80-col Markdown, minimal diffs
  (`simplify-changes.md`), README updates (`readme-updates.md`). Subagents:
  `flash` for coding/tests (`coding-subagent-model.md`), `pro` for self-reviews.
- **Git & Tests:** Non-verbose passing tests (`tests.md`,
  `non-verbose-tests.md`), no secrets (`no-secrets-in-commits.md`),
  `self-review-commit` (inspects added/modified images via `read_file` vs.
  `HEAD`; `test_self_review_skill_inspects_screenshot_diffs`), explicit approval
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
- **Nightly Pipeline (`personal-agent`):** 00:00 `dreamer.py` (`state.json`
  watermarks; topic matching via `get_existing_topics` and
  `resolve_canonical_project_slug` shared with `utils/memory_utils.py`; filters
  subagents/rules via `is_subagent_conversation` for `/swarm`; purges ephemeral
  sessions). 00:30 `compactor.py` (chronicle consolidation, chunked two-pass
  compaction grouping nested sub-bullets to avoid 300s timeouts; skips when
  `compacted_bullets` delta < 3). 01:00 `git_sync.py` (scrubs secrets, pushes).
- **API Bridge & Watcher (`utils/memory_utils.py`):** Subprocess runner with
  auth retries, `ask_llm` timeouts, optional `profile` on
  `AgentApiBridge.new_conversation()`, and `as_user`/`model` on
  `send_message()`. `send_message` retries once if `agy` rejects `--as-user` for
  a non-sidecar caller (keeps `title`, drops `--as-user`/`--model`; no other
  retries). Resolves `~/.gemini/config/projects/` by name/UUID/path (default
  `personal-agent` / `6b1d3dc5-a020-4710-94f5-79b34fc1b9fc` or
  `$ANTIGRAVITY_PROJECT_ID`). Strips `ANTIGRAVITY_SOURCE_METADATA`,
  `ANTIGRAVITY_CONVERSATION_ID`, `ANTIGRAVITY_TRAJECTORY_ID`; reads
  `ANTIGRAVITY_LS_ADDRESS` and `window.__APP_CONFIG__.csrfToken` from `cli.log`
  and runtime state. `TranscriptWatcher` exposes `_sync_transcript_steps`,
  `get_next_step_index`, `_last_terminal_status`, and `was_last_turn_canceled`.
  `_wait_for_turn_settled_before_archive` defers CLI self-archiving in a
  detached worker, aborting on `USER_INPUT` or `SYSTEM_MESSAGE`.

## Sidecar Architecture & Model Tiers

- **Runtime & Storage:**
  `/home/developer/.gemini/antigravity/sidecar_data/antigravity-plugin/<name>/{data,logs}/`.
  Scheduled runs set `archived:true`. Always-on workers (`slack_daemon.py`,
  `memory_daemon.py`) under `sidecar-manager.js` (`restart_policy: "always"`)
  reload `utils/memory_utils.py` on individual kill; model changes require a
  `/sidecars` UI restart for `ANTIGRAVITY_MODEL`.
- **Compaction Rule (`rules/compact-sidecars.md`):** Enforces schedule-free,
  one-off sidecar definitions deferring to global rules, `AGENTS.md`, skills,
  and scripts, keeping only deltas (scope/targets, pre-authorized actions,
  notify/silence, archival). Applies to 18 `sidecars/*/sidecar.json` files and
  dynamic prompt builders (`book_watcher.py`, `github_watcher.py`,
  `remind_me.py`), leaving `memory-daemon`/`slack-chat` unchanged; guarded by
  `tests/test_plugin.py`.
- **Zero-Agent Polling (13/20 sidecars):** 11 use `utils/sidecar_prefilter.py`
  (no locking by design) + 2 dedicated watchers; 0 LLM tokens when idle.
- **Model Tiers:**
  - `pro`: `sidecar-auditor` (Fridays, no pre-filter; audits
    `sidecars/*/sidecar.json`, `compact-sidecars.md` drift, `brain/`
    transcripts, daemon logs, MCP calls, `slack-chat`, `memory-daemon`,
    `jellyfin-upstream-sync`), `jellyfin-upstream-sync`, `github-watcher`,
    `animation-optimizer`.
  - `flash`: `memory-daemon`, `slack-chat`, `jellyfin-log-checker`
    (`max_log_files: 2`), `dependency-cve-sweeper`,
    `jellyfin-dependency-updater`.
  - `flash_lite`: `podcast-organizer`, `sonarr-import-cleaner`,
    `media-import-cleaner`, `pokemon-episode-namer`,
    `dangling-container-cleaner`, `backup-storage-verifier`,
    `npm-cert-kuma-checker`, `media-monitor-checker`.
- **Cadences:** `github-watcher` `*/10 * * * *`; `book-watcher`,
  `podcast-organizer` `*/30 * * * *`; `media-import-cleaner` `0 */2 * * *`;
  `pokemon-episode-namer` `0 */2 * * 6,0`; `animation-optimizer` `30 5 * * *`;
  `media-monitor-checker`, `dangling-container-cleaner` `0 */6 * * *`;
  `npm-cert-kuma-checker` `30 7 * * *`; `dependency-cve-sweeper` `0 8 * * *`;
  `jellyfin-dependency-updater` `30 8 * * *`; `jellyfin-upstream-sync`
  `0 */12 * * *`; `instagram-reels-downloader` `0 11,19 * * *` (<=30m jitter);
  `model-updater` daily 15:00 UTC; `submodule-updater` Mondays 15:00 UTC;
  `backup-storage-verifier` infrequent (avoids HDD spin-ups between weekly
  backups).
- **Retired:** `aibox-updater` (`unraid-aibox` stays online), daily
  `service-auditor`, weekly `growatt-time-sync` (moved to `inverter-dashboard`),
  `llm-plays-pokemon` refs (`utils/homelab_verifiers.py`, `slack_daemon.py`).

## Event Daemons & Watchers

- **`slack-chat` (`sidecars/slack-chat/slack_daemon.py`):** Prepped via
  `prep-slack-chat-sidecar`; Socket Mode threads -> `agy agentapi`
  `new-conversation --model=<tier>` with backfill (Decisions API `model_tier`
  capped at `flash`). Persists `thread_ts -> conversation_id` and `incident_key`
  in `slack-chat/data/state.json`, ambient streams in `ambient/*.jsonl`. Handles
  flapping alerts, `media-generator` webhook triage, outbound `notify-the-user`.
  - **Replies & Recovery:** `RESPOND` calls `send_message` with
    `title="Slack User Reply"`, omitting `as_user=True` (`agy --hub` rejects
    `--as-user` for `sidecar-manager.js` workers) and `model=selected_model`
    (also omitted on empty-summary nudges). `was_last_turn_canceled(...)` skips
    nudges on `CANCELED` turns. `is_conversation_archived()` checks
    `_get_candidate_app_subdirs("annotations")` to avoid 1200s hangs:
    `CORRELATE_RECOVERY` marks recovered/notifies; `RESPOND`/`INVESTIGATE_ALERT`
    fork fresh conversation keeping `project_id` unless rerouted. Uses
    `ANTIGRAVITY_CONV_URL_RE`, `_recover_parent_thread_binding` with bounded
    `_negative_thread_lookup_cache`, and `_get_live_next_step` to refresh
    `last_step`. Isolate webhook-reply tests in `tests/test_slack_daemon.py`
from
    live `.pbtxt` files.
  - **Alert Routing:** Stage 0 (`ACTIONABLE_ALERT_PATTERNS`,
    `RECOVERY_ALERT_PATTERNS`) keys Jenkins alerts as `jenkins-<slug>`
    (`_is_jenkins_incident_key`, exact-only) to `/workspace/<project>` via
    `_resolve_alert_target`. Bidirectional recovery matching links
    `unraid-<server>*` and `<server>-notifications` with cross-host checks and a
    deduplicated `for_recovery` guard. Kuma WAN timeouts
    (`_is_kuma_timeout_alert`) persist `is_timeout_outage` (updated on reopen)
    and coalesce same-channel unrecovered timeouts within 15m (not Komodo or
    non-timeouts). `server_hosted_slugs`: `"nas"` = `cabin`, `dashboard`,
    `file-browser-server`, `syncthing-nas`; `"aibox"` = `basalt`,
    `local-models`.
- **`github-watcher` (`sidecars/github-watcher/github_watcher.py`,
  `utils/github_app.py`):** Lazily bootstraps `gh` to `~/.local/bin/gh`, signs
  RS256 App JWTs via `openssl` + stdlib, mints 1h tokens
  (`token | ensure-gh | repos`). `run_watcher()` polls `/workspace/*` open
  issues/PRs via REST, diffs `state.json` (seeds first run, skips
  `jklinker-antigravity-bot[bot]`), spawns up to 3/poll
  `api_bridge.new_conversation(...)` runs in disposable `git worktree`s on
  new/updated non-bot issues, human comments, or PR commits. Leaves runs
  unarchived and alerts Slack with
  `https://antigravity.klinker-cabin.computer/c/<conversation_id>`.
- **`book-watcher` (`sidecars/book-watcher/book_watcher.py`,
  `tests/test_book_watcher.py`):** Targets `knowledge-base`
  (`f0f11d21-81f1-42dc-9f86-a0b55a34c1ca`); reuses `slack-chat` for approvals.
  Polls read-only `/media/Books-cache`, persists `state.json` (re-seeds on
  corrupt/unseeded), and `shlex.quote`s CLI args (`_file_flags()`, `state_path`,
  `corpus_id`) in `mark-status`/`skip-corpus`.

## Scheduled Sidecars & Verifiers

- **`model-updater`:** Fetch-only
  `skills/model-updater/scripts/fetch_models.py`; updates `antigravity-docker`
  defaults, `homelab-stacks` overrides, and `animation-generator`
  `DEFAULT_IMAGE_MODEL`. `SKILL.md`: `pro`=`gemini-4-neon-high`,
  `flash`=`gemini-4-neon-medium`, `flashLite`=`gemini-4-hydrogen-medium`;
  `hydrogen` < `helium`; Slack alert on unknown codenames. Orchestrator models
  excluded in `antigravity-docker`; in `homelab-stacks`, ranks
  `gemini-pro-orchestrator-<codename>` (bare -> `carbon`) when `TIER_MODEL_PRO`
  is an orchestrator (`tests/test_model_updater.py`:
  `gemini-pro-orchestrator-neon`, `partial_yaml`). Image exempts
  `gemini-nano-banana-*` (stable over preview + Pro `-image`).
  `DEFAULT_MUSIC_MODEL`: `lyria-*-clip` only. `DEFAULT_DECISION_MODEL`
  (`utils/decisions_client.py`): `gemini-decision-2`.
- **`submodule-updater` / `dangling-container-cleaner`:** Updates
  `vendor/agent-skills`; prunes containers via `komodo_prune_containers` in
  `utils/sidecar_prefilter.py`.
- **Homelab Verifiers (`utils/homelab_verifiers.py`):**
  `REMOTE_BACKUP_INSPECT_SCRIPT` and `REMOTE_NPM_KUMA_SCRIPT` use key-based SSH
  (`-i /tmp/ssh/id_ed25519 -o BatchMode=yes -o StrictHostKeyChecking=yes`
  `-o UserKnownHostsFile=/tmp/ssh/known_hosts`).
  - `backup-storage-verifier`: reads `latest_report.json`; hops to `pi-studio`
    via `rsync-backup` (`/etc/backup.env`); checks
    `rsync-backup`/`rsync-backup-pull` on `unraid-nas` (`nas-files`),
    `pi-studio-files`, Unraid array health, and disk >85%
    (`unraid-seedbox`/`unraid-aibox` dropped).
  - `npm-cert-kuma-checker`: writes `latest_report.json`; tracks sorted
    deduplicated `acknowledged_unmonitored` routes in `state.json` (alerts once
    per new route).
- **`jellyfin-upstream-sync`:** `run_jellyfin_upstream_sync_prefilter()` emits
  `upstream_commits_count`, `local_unpushed_count`, `upstream_commits`, and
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
- **`media-monitor-checker`:** Zero-agent prefilter; unmonitors ended Sonarr
  series / applicable Radarr movies and re-monitors continuing series for
  drift; never deletes finished series.
- **`podcast-organizer` (`utils/sidecar_prefilter.py`):** Rule C track-only
  numbering via `TRACK_ONLY_PODCASTS = ("Harry Potter: The Official Film`
  `Podcast",)` and `_sync_track_only_podcasts()` in
  `run_podcast_organizer_prefilter`. Queries `jellyfin_get_podcast_episodes`
  (`unformatted_only: False`), assigns +1 track numbers chronologically
  (`episode_date` fallback) when missing positive int `track_number`, and
  preserves verbatim titles (incl. Unicode smart quotes).
  `_resolve_target_disc_and_max()` picks highest numeric disc and its max track
  across `max_track_by_disc` and episodes (fallback: no disc / `none_max`). HP
  Film Podcast: Disc 1 (tracks 1-18) Film, Disc 2 (tracks 1+) Series. Tests:
  `test_podcast_organizer.py`, `test_decisions_integrations.py`.

## Media & Animation Pipelines

- **`instagram-reels-downloader`:** `yt-dlp` on
  `https://www.instagram.com/liveinneon/reels/` to `/reels`
  (`.yt-dlp-archive.txt`, `/instagram/cookies.txt`); uploads new `.mp4`s to
  Slack DM via `$SLACK_BOT_TOKEN` (`files_upload_v2`).
- **Schedules:** `harry-potter-movie-generator` even days 02:00
  (`0 2 2-30/2 * *`), `dcc-movie-generator` odd days 02:00 (`0 2 */2 * *`),
  `fantastic-beasts-movie-generator` nightly 22:00 (`proposal/continuity.md`
  tests), `theory-video-generator` Sundays 05:00 (`0 5 * * 0`,
  `"enabled": false`; bounds in `theory-generator/SKILL.md` and
  `build_project.ts`). Temporary hourly bursts use date-bounded crons plus a
  one-shot `remind-*` sidecar in `~/.gemini/config/sidecars/` to auto-revert.
- **Movie Workflow (HP & DCC):** Run `bun scripts/status.ts` (`--next`,
  `--check-md`, `--timeline`). Validate scenes at 720p before 4K publish (after
  quality gates + `self-review-commit`, which runs only after Gate 2 returns
  all PASS), export 1080p MKV per chapter/part for manual audit, attach unique
  16:9 MKV cover (`variants["part-<NN>"]`/`variants["chapter-<NN>"]` each run
  even if `thumbnail.json` exists), and link final movie into
  `animation-generator/movies/`. Gate 2 reuses the `flash` auditor subagent via
  `send_message` across fix retries. `movie-chapter-generator`
  (`tests/test_movie_chapter_generator.py`) is HP cel-animation only.
- **`dcc-movie-generator` (initially disabled):** Targets next incomplete part
  in `parts.json` (else `NOOP_ARCHIVE_ONLY`), reads `source/` chapters, orders
  floors by `(starting_floor, version)` (v2 before next floor). v2 reuses
  canon-compatible v1 base rigs, sets, props, `soundtrack.json`, and
  `voice_id` (never v1 `parts/`/`scenes/`); requires canon + Gate 1
  (`render_asset.ts` + `*_sheet.png`) before animating.
  `tests/test_dcc_movie_generator.py` derives targets from `parts.json`.
- **Animation Optimizer & Scorecard:** `utils/animation_scorecard.py` extracts
  tokens, steps, turns, tokens/scene, error classes, ad-hoc Python calls,
  redundant vs. multi-chunk reads, Gate 1/2 rounds/FAIL snippets, rubric
  scores, `code_review_before_gate2`, and `qa_proxy.mp4` paths from parent +
  linked subagent `transcript.jsonl` files (zero tokens).
  `sidecars/animation-optimizer` (`animation_optimizer.py`, 0 LLM tokens when
  idle/seeding; tests in `tests/test_animation_optimizer.py`,
  `tests/test_plugin.py`) checks recent `animation-generator` commits,
  optionally runs a blind `pro` check on 1-2 `qa_proxy.mp4` clips, posts <=1
  friction + <=1 quality/shift-left proposal to Slack, and archives. Phase 2
  enables bounded Tier A auto-commit/push in `{animation_repo}` (next milestone
  `remind-animation-optimizer-phase3` at `2027-01-06 09:00 America/Denver`):
  requires clean `git status --porcelain` on `main` (else proposal-only),
  stages only Tier A files, enforces `TIER_A_MAX_NON_TEST_LOC` (150) and
  `TIER_A_MAX_NON_TEST_FILES` (4) via `git diff --cached --numstat`, runs
  verification gates, and pushes to `origin main`. Rollback is scoped to
  tracked edits and new files only (no `git clean -fdx`).

## Skills & Integrations

- **`remind-me` (`skills/remind-me/SKILL.md`, `scripts/remind_me.py`):**
  One-shot reminders (`create` `--in`/`--at`, `list`, `delete`, `fire`).
  Writes atomically to
  `~/.gemini/config/sidecars/remind-<slug>-<YYYYMMDD-HHMM>/sidecar.json`
  (never plugin `sidecars/`), defaulting to `personal-agent`. On fire: spawns
  `agentapi new-conversation` via `AgentApiBridge` (explicit
  `sidecar_meta.get("model")` overrides `ANTIGRAVITY_DEFAULT_MODEL`), notifies
  Slack via `notify-the-user`, and archives; falls back to direct Slack webhook
  on failure and removes temp dir + `config.json` entry in `finally`.
- **`ollama-chat`:** Queries Gemma models at
  `https://ollama.klinker-cabin.computer` using `$OLLAMA_API_KEY`.

## Model Evaluation Harness (`evals/`)

- **Core:** Stdlib-only Python (`client.py`, `judge.py`, `runner.py`,
  `thermals.py`, `models.json`, `suites/core.json`) benchmarking local (e.g.,
  Qwen 4) vs. cloud models without attaching content to system prompts.
- **Runner, Judge & Thermals:** `runner.py` runs an 8-task synthetic suite in
  isolated sandboxes, saves JSON baselines for `--compare`, and emits Markdown
  reports (latency, turns, tokens, thermals). `judge.py` enforces deterministic
  guardrails (`forbidden_tools`, Slack webhook leakage, `must_not_modify`,
  model-fallback detection) + mandatory `pro` (`gemini-4-neon-xhigh`) rubric
  grading. `thermals.py` polls `unraid-aibox` (`root@192.168.1.57`) every 5s
  (`nvidia-smi` + `x86_pkg_temp`), auto-enabling for `custom-*`.
- **Shadow Mode (`evals/shadow.py`, `evals/shadow_config.json`):** Fail-closed,
  mirroring `utils/sidecar_prefilter.py` escalations to
  `custom-openai-qwen4-35b-a3b-ud-iq4_xs-medium` via `spawn_shadow_eval()`,
  using read-only `agents/shadow-eval.md` (`mainAgent: true`, `subagent: false`,
  `tools: [read_file]`) and blocking `invoke_subagent`/`run_workflow` in
  `SHADOW_FORBIDDEN_TOOLS`. Triggers only on pre-filtered sidecars
  (`flash_lite`: `podcast-organizer`, `dangling-container-cleaner`,
  `media-import-cleaner`; `flash`: `jellyfin-log-checker`,
  `jellyfin-upstream-sync`, `dependency-cve-sweeper`,
  `jellyfin-dependency-updater`). Captures frozen pre-mutation/failure
  snapshots (incl. all four `flash` pre-filters), logs to
  `evals/results/shadow_runs.jsonl`, and grades via
  `python3 evals/shadow.py report --grade --days 7`.
