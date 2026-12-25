---
topic: antigravity-plugin
category: project
tags: [antigravity, plugin, sidecars, skills, rules]
updated_at: 2026-12-25T07:02:32.908030+00:00
compacted_at: 2026-12-22T07:32:21.074035+00:00
compacted_bullets: 43
compacted_chars: 15367
confidence: 1.0
---

# Project Context: Antigravity Plugin

Repo `/workspace/antigravity-plugin` (`~/.gemini/config/plugins.json`, `main`
from `git@github.com:klinker41/antigravity-plugin.git`). Houses `rules/`,
`skills/`, `agents/`, `evals/`, `hooks.json`, `sidecars/*/sidecar.json`,
`mcp_config.json`, and `vendor/agent-skills`.

## Development Rules & Invariants

- **Container & Web:** Never kill `auth-proxy.js`, infra ports (4400, 4402,
  4405, 7681, 8080), or run `pkill bun`
  (`rules/docker-container-environment.md`). Web apps use Bun, Hono, minimal
  deps (`rules/web-app-architecture.md`), port 4401 routed to
  `https://prototype.klinker-cabin.computer` (`rules/web-service-port.md`).
- **Style & Subagents:** Kebab-case naming, 80-col Markdown, minimal diffs
  (`rules/simplify-changes.md`), README updates (`rules/readme-updates.md`).
  Subagents use `flash` for coding/tests (`rules/coding-subagent-model.md`) and
  `pro` for self-reviews.
- **Git & Tests:** Passing non-verbose tests (`rules/tests.md`,
  `rules/non-verbose-tests.md`), no secrets (`rules/no-secrets-in-commits.md`),
  `self-review-commit` (`rules/self-review-before-commit.md`), and explicit
  approval before push (`rules/git-push.md`). `rules/commit-co-author.md`
  appends `Co-authored-by: Antigravity`
  `<359595847+jklinker-antigravity-bot[bot]@users.noreply.github.com>`. Run
  `python3 -m unittest discover -s tests`; `tests/test_plugin.py` asserts exact
  `rules/` contents (update with rule edits).

## Memory System (`sidecars/memory-daemon`)

- **Store & Injection:** `$MEMORY_DIRECTORY` (`profile.md`, `index.md`,
  `projects/`, `knowledge/`, `daily/`, `monthly/`, `yearly/`) via
  `lookup-memory` and `save-memory`. `hooks/inject_memory.py` injects on turn 1
  (`initialNumSteps == 0`, `invocationNum == 1`).
- **Nightly Pipeline (`personal-agent`):**
  - 00:00 `dreamer.py`: `state.json` watermarks; topic matching via
    `get_existing_topics` and `resolve_canonical_project_slug` (shared with
    `utils/memory_utils.py`); filters subagents/rules
    (`is_subagent_conversation` for `/swarm`); purges ephemeral sessions.
  - 00:30 `compactor.py`: chronicle consolidation and chunked two-pass
    compaction (groups nested sub-bullets with parents) to avoid 300s timeouts;
    skips re-compaction when `compacted_bullets` delta < 3.
  - 01:00 `git_sync.py`: scrubs secrets and pushes memory repo.
- **Agent API Bridge & Transcript Watcher (`utils/memory_utils.py`):**
  Subprocess runner with auth retries, `ask_llm` timeouts, optional `profile` on
  `AgentApiBridge.new_conversation()`, and optional `as_user`/`model` on
  `AgentApiBridge.send_message()`. Resolves `~/.gemini/config/projects/` by
  name, UUID, or path (default `personal-agent` /
  `6b1d3dc5-a020-4710-94f5-79b34fc1b9fc` or `$ANTIGRAVITY_PROJECT_ID`). Strips
  `ANTIGRAVITY_SOURCE_METADATA`, `ANTIGRAVITY_CONVERSATION_ID`, and
  `ANTIGRAVITY_TRAJECTORY_ID`; reads `ANTIGRAVITY_LS_ADDRESS` and
  `window.__APP_CONFIG__.csrfToken` from `cli.log` and runtime state.
  `TranscriptWatcher` exposes `_sync_transcript_steps`, `get_next_step_index`,
  `_last_terminal_status`, and `was_last_turn_canceled`; CLI self-archiving
  defers to a detached worker that waits for turn settle and aborts on new
  `USER_INPUT`.

## Sidecar Architecture & Model Tiers

- **Runtime & Storage:** Data and zero-agent pre-filter logs live under
  `/home/developer/.gemini/antigravity/sidecar_data/antigravity-plugin/`
  (`*/data/`, `*/logs/`). Scheduled runs archive conversations
  (`archived:true`). Continuous workers (`slack_daemon.py`, `memory_daemon.py`)
  under `sidecar-manager.js` (`restart_policy: "always"`) reload
  `utils/memory_utils.py` on individual kill; model changes need a `/sidecars`
  UI restart for `ANTIGRAVITY_MODEL`.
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
    `npm-cert-kuma-checker`, and consolidated Radarr/Sonarr checker.
- **Retired:** `aibox-updater` (`unraid-aibox` stays online), daily
  `service-auditor`, weekly `growatt-time-sync` (DST-aware RTC sync moved to
  `inverter-dashboard`), and `llm-plays-pokemon` refs
  (`utils/homelab_verifiers.py`, `slack_daemon.py`).

## Daemons & Event Integrations

- **Slack (`sidecars/slack-chat/slack_daemon.py`):** Prepped via
  `prep-slack-chat-sidecar`; bridges Socket Mode threads to `agentapi`
  (`agy agentapi new-conversation --model=<tier>`) with backfill, capping
  Decisions API `model_tier` at `flash`. Persists `thread_ts -> conversation_id`
  and `incident_key` in `slack-chat/data/state.json` and ambient streams in
  `ambient/*.jsonl`. Handles flapping alerts, `media-generator` webhook triage,
  and outbound `notify-the-user`.
  - **Replies & Thread Recovery:** Uses standard `send_message` with
    `title="Slack User Reply"` (no `as_user=True`, since `agy --hub` rejects
    `--as-user` for `sidecar-manager.js` workers) and omits `as_user`/model on
    empty-summary nudges; deferred self-archive aborts on `USER_INPUT` or
    `SYSTEM_MESSAGE`, and `was_last_turn_canceled(...)` skips nudges on
    `CANCELED` turns. Uses
    `ANTIGRAVITY_CONV_URL_RE`, `_recover_parent_thread_binding` with bounded
    `_negative_thread_lookup_cache` for `conversations_replies`, and
    `_get_live_next_step` to update `last_step` before replies/recovery (avoids
    stale `last_step_index=0` on webhook-bound threads).
  - **Alert Routing & Correlation:** Stage 0 (`ACTIONABLE_ALERT_PATTERNS`,
    `RECOVERY_ALERT_PATTERNS`) keys Jenkins alerts as `jenkins-<slug>`
    (`_is_jenkins_incident_key`, exact-only) and routes to
    `/workspace/<project>` via `_resolve_alert_target`. Kuma WAN timeouts
    (`_is_kuma_timeout_alert`) persist `is_timeout_outage` (updated if reopened
    on a different failure mode) and coalesce same-channel unrecovered timeouts
    within 15m without affecting Komodo or non-timeout alerts.
    `server_hosted_slugs["nas"]` includes `cabin`, `dashboard`,
    `file-browser-server`, and `syncthing-nas`.
- **GitHub Watcher (`sidecars/github-watcher/`, `utils/github_app.py`):** Runs
  `python3 github_watcher.py` on `*/10 * * * *` (zero LLM quota when idle).
  `github_app.py` lazily bootstraps `gh` into `~/.local/bin/gh`, signs RS256
  App JWTs via `openssl` + stdlib (no pip deps), and mints 1h tokens
  (`token | ensure-gh | repos`). `run_watcher()` polls `/workspace/*` open
  issues/PRs via REST, diffs `github-watcher/data/state.json` (seeds first run,
  skips `jklinker-antigravity-bot[bot]`), and calls
  `api_bridge.new_conversation(...)` on new/updated non-bot issues, human
  comments, or PR commits (max 3/poll) in disposable `git worktree`s. Leaves
  runs unarchived and alerts Slack with
  `https://antigravity.klinker-cabin.computer/c/<conversation_id>`.

## Scheduled Sidecars

- **Updaters:**
  - `model-updater` (daily 15:00 UTC; merged `pro-model-updater` +
    `tts-model-updater`): fetch-only
    `skills/model-updater/scripts/fetch_models.py`. Updates
    `antigravity-docker` tier defaults, `homelab-stacks` overrides, and
    `animation-generator`'s `DEFAULT_IMAGE_MODEL`.
    `skills/model-updater/SKILL.md`: `pro`=`gemini-4-neon-high`,
    `flash`=`gemini-4-neon-medium`, `flashLite`=`gemini-4-hydrogen-medium`;
    `hydrogen` < `helium`; alerts Slack on unknown codenames. Orchestrator
    models stay excluded for `antigravity-docker`; in `homelab-stacks`, when
    `TIER_MODEL_PRO` is an orchestrator model (no thinking suffix), ranks
    `gemini-pro-orchestrator-<codename>` (bare `gemini-pro-orchestrator` maps
    to `carbon`) via the Pro progression and alerts Slack on unrecognized
    codenames (`tests/test_model_updater.py` covers
    `gemini-pro-orchestrator-neon` and omitted-var `partial_yaml`). Image
    category exempts `gemini-nano-banana-*` from `nano` exclusion (stable over
    preview plus Pro `-image`). `DEFAULT_MUSIC_MODEL`: `lyria-*-clip` only;
    `DEFAULT_DECISION_MODEL` (`utils/decisions_client.py`): `gemini-decision-2`.
  - `submodule-updater` (Mondays 15:00 UTC): updates `vendor/agent-skills`.
- **Homelab & Maintenance:**
  - `dangling-container-cleaner` (`0 5,17 * * *`): runs
    `komodo_prune_containers` deterministically via
    `utils/sidecar_prefilter.py`.
  - **Homelab verifiers** (`utils/homelab_verifiers.py`):
    `REMOTE_BACKUP_INSPECT_SCRIPT` and `REMOTE_NPM_KUMA_SCRIPT` use key-based
    SSH (`ssh -i /tmp/ssh/id_ed25519 -o BatchMode=yes`
    `-o StrictHostKeyChecking=yes -o UserKnownHostsFile=/tmp/ssh/known_hosts`)
    instead of `sshpass`.
    - `backup-storage-verifier`: reads diagnostics from
      `backup-storage-verifier/latest_report.json`; hops into `pi-studio` via
      `rsync-backup` (`/etc/backup.env`), monitors `rsync-backup` /
      `rsync-backup-pull` on `unraid-nas` (`nas-files`), `pi-studio-files`,
      Unraid array health, and disk capacity (>85%); drops retired
      `rsync-backup` checks on `unraid-seedbox`/`unraid-aibox`.
    - `npm-cert-kuma-checker`: writes pre-filter output to
      `npm-cert-kuma-checker/latest_report.json` and tracks sorted,
      deduplicated `acknowledged_unmonitored` routes in `state.json` so each
      new unmonitored NPM route alerts once.
  - `jellyfin-upstream-sync` (`0 */12 * * *`):
    `run_jellyfin_upstream_sync_prefilter()` emits `upstream_commits_count`,
    `local_unpushed_count` (`int` or raw/error), `upstream_commits`, and
    `upstream_diff_stat` (`<branch>...upstream/<branch>`). Merges
    `MakD/AFinity` into `jellyfin-client`, discards modify/delete conflicts and
    non-English Weblate locales (keeps `values-night/`) via `git rm -f`, and
    strips new files in deleted feature paths
    (`git diff --diff-filter=A --name-only "$PRE_MERGE_HEAD"`). Runs Gradle
    checks (`ktfmtCheck`, `checkCancellationRethrow`, `checkItemProjection`,
    `:app:lintDebug`, `testDebugUnitTest`,
    `:app:testDebugScreenshotTestDefaultTestSuite`), updates
    `:app:updateLintBaselineDebug` (screenshot baselines only for intentional UI
    changes), and commits baselines before pushing.
  - `jellyfin-dependency-updater` (`jellyfin_deps_checker.py`): updates Gradle,
    version catalog, and Android tooling in `/workspace/jellyfin-client`;
    migrates breaking APIs and notifies on code changes.
- **Media & Animation Pipelines:**
  - `instagram-reels-downloader` (`0 11,19 * * *`, <=30m jitter): `yt-dlp` on
    `https://www.instagram.com/liveinneon/reels/` to `/reels`
    (`.yt-dlp-archive.txt`, `/instagram/cookies.txt`); uploads new `.mp4`s to
    Slack DM via `$SLACK_BOT_TOKEN` (`files_upload_v2`).
  - **Schedules** (commit `e30ae25`): `harry-potter-movie-generator` runs even
    days at 2:00 AM (`0 2 2-30/2 * *`), `dcc-movie-generator` odd days at
    2:00 AM (`0 2 */2 * *`), and `theory-video-generator` Sundays at 5:00 AM
    (`0 5 * * 0`; ships `"enabled": false`).
  - **Movie workflow:** Validates scenes at 720p before 4K publish (after
    quality gates + `self-review-commit`), exports 1080p MKV per chapter/part
    for manual audit, generates/inspects/attaches 16:9 MKV cover thumbnails
    (commit `6b04f94`, incl. `dcc-movie-generator` Step 5 and unit tests), and
    links final movie into `animation-generator/movies/`. Gate 2 in
    `dcc-movie-generator` and `harry-potter-movie-generator` reuses the `flash`
    auditor subagent via `send_message` across fix retries.
  - `movie-chapter-generator` (`tests/test_movie_chapter_generator.py`): Harry
    Potter cel-animation only.
  - `dcc-movie-generator` (`sidecars/dcc-movie-generator/sidecar.json`,
    initially disabled): targets next incomplete part in `parts.json` (else
    `NOOP_ARCHIVE_ONLY`), reads `source/` chapters, and orders floors by
    `(starting_floor, version)` (v2 before next floor). v2 reuses
    canon-compatible v1 base rigs, sets, props, `soundtrack.json`, and
    `voice_id` (never v1 `parts/`/`scenes/`); requires canon + Gate 1
    (`render_asset.ts` + `*_sheet.png`) before animating.
    `tests/test_dcc_movie_generator.py` derives targets dynamically from
    `parts.json`.

## Skills & Integrations

- **`remind-me`** (`skills/remind-me/SKILL.md`, `scripts/remind_me.py`):
  One-shot reminders (`create` via `--in`/`--at`, `list`, `delete`, `fire`).
  Writes sidecars atomically to
  `~/.gemini/config/sidecars/remind-<slug>-<YYYYMMDD-HHMM>/sidecar.json`
  (never plugin `sidecars/`), defaulting to `personal-agent`. On fire, spawns
  `agentapi new-conversation` via `AgentApiBridge` (explicit
  `sidecar_meta.get("model")` overrides `ANTIGRAVITY_DEFAULT_MODEL`) to run the
  task, notify Slack via `notify-the-user`, and archive the conversation; falls
  back to direct Slack webhook on failure and removes the temp dir and
  `config.json` entry in a `finally` block.
- **`ollama-chat`**: Queries Gemma models at
  `https://ollama.klinker-cabin.computer` using `$OLLAMA_API_KEY`.
- **`self-review-commit`** (`skills/self-review-commit/SKILL.md`): Reviewer
  sub-agents visually inspect added/modified images via `read_file`, comparing
  modifications against `HEAD` (via `git show HEAD:<path>` to a temp file) to
  catch visual regressions. Covered by
  `test_self_review_skill_inspects_screenshot_diffs` in `tests/test_plugin.py`.

## Model Evaluation Harness (`evals/`)

- **Core:** Stdlib-only Python harness (`client.py`, `judge.py`, `runner.py`,
  `thermals.py`, `models.json`, `suites/core.json`) benchmarking local models
  (e.g., Qwen 4) against cloud models without attaching content to system
  prompts.
- **Runner, Judge & Thermals:** `runner.py` runs an 8-task synthetic suite in
  isolated sandboxes, saves JSON baselines for `--compare`, and emits Markdown
  reports (latency, turns, tokens, thermal peaks). `judge.py` enforces
  deterministic guardrails (`forbidden_tools`, Slack webhook leakage,
  `must_not_modify`, model-fallback detection) plus mandatory `pro`
  (`gemini-4-neon-xhigh`) rubric grading. `thermals.py` polls `unraid-aibox`
  (`root@192.168.1.57`) every 5s (`nvidia-smi` + `x86_pkg_temp`) and
  auto-enables for `custom-*` model IDs.
- **Shadow Mode (`evals/shadow.py`, `evals/shadow_config.json`):** Fail-closed
  evaluation mirroring `utils/sidecar_prefilter.py` escalations to
  `custom-openai-qwen4-35b-a3b-ud-iq4_xs-medium` via `spawn_shadow_eval()`,
  using read-only profile `agents/shadow-eval.md` (`mainAgent: true`,
  `subagent: false`, `tools: [read_file]`) and blocking `invoke_subagent` and
  `run_workflow` in `SHADOW_FORBIDDEN_TOOLS`.
  - Triggers only on pre-filtered sidecars: `flash_lite` (`podcast-organizer`,
    `dangling-container-cleaner`, `media-import-cleaner`) and `flash`
    (`jellyfin-log-checker`, `jellyfin-upstream-sync`,
    `dependency-cve-sweeper`, `jellyfin-dependency-updater`). Daemons
    (`slack-chat`, `memory-daemon`) and `github-watcher`/`model-updater` bypass
    `sidecar_prefilter.py`.
  - `sidecar_prefilter.py` captures frozen pre-mutation/failure snapshots on
    escalation (including all four `flash` pre-filters). Paired runs log to
    `evals/results/shadow_runs.jsonl` and grade via
    `python3 evals/shadow.py report --grade --days 7`.

- The media-monitor-checker sidecar
(sidecars/media-monitor-checker/sidecar.json) runs weekly on Sundays at 3:00 AM
(0 3 * * 0) via the zero-agent pre-filter in utils/sidecar_prefilter.py, logging
runs under sidecar_data/antigravity-plugin/media-monitor-checker/logs/.
- The media-monitor-checker sidecar only unmonitors ended Sonarr series (and
applicable Radarr movies) and re-monitors continuing series to prevent drift; it
does not delete or remove finished series from the library.

- In `sidecars/slack-chat/slack_daemon.py`, `RESPOND` replies and empty-summary
nudges must not pass `as_user=True` or `model=selected_model` to
`AgentApiBridge.send_message`; pass `title="Slack User Reply"` for `RESPOND`
replies instead.
- `AgentApiBridge.send_message` in `utils/memory_utils.py` includes a fallback
retry when `agy` rejects `--as-user` for a non-sidecar caller (preserving
`title`, dropping `--as-user`/`--model`) and does not retry on unrelated errors.
- `_wait_for_turn_settled_before_archive` in `utils/memory_utils.py` aborts
deferred self-archiving on either `USER_INPUT` or `SYSTEM_MESSAGE` so standard
`send-message` Slack follow-ups are handled.
