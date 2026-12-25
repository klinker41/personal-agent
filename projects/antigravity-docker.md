---
topic: antigravity-docker
category: project
tags: [project, antigravity-docker]
updated_at: 2026-12-25T07:31:59.926740+00:00
compacted_at: 2026-12-25T07:31:59.926740+00:00
compacted_bullets: 23
compacted_chars: 13502
confidence: 0.95
---

# Project: Antigravity-Docker

## Container Runtime, Build & CI/CD
- **Runtime Security:** Non-root `developer` via `gosu` (dynamic `PUID`/`PGID`,
  no passwordless sudo, `umask 0002` on `conversations/`, `brain/`, and
  `annotations/`). SSH web terminal (`ttyd` via `HOST_SSH_DIR`) replaces
  `/var/run/docker.sock`.
- **CI/CD & Image Tags:** Jenkins job `antigravity-docker` on `unraid-nas`
  (`/mnt/user/docker/jenkins/home/jobs/antigravity-docker/config.xml`) builds
  `slim` and `full` targets, extracts `AGY_VERSION` via `docker run --rm`
  `--entrypoint agy jklinker/antigravity:slim --version | tr -d '[:space:]'`,
  pushes `jklinker/antigravity:{latest,slim,<AGY_VERSION>,<AGY_VERSION>-slim}`
  (legacy `jklinker/antigravity-docker:latest`), and triggers Komodo
  `DeployStack` for `nas-ai` (`antigravity` service).
- **Workspace Mounts:** `/mnt/user/ai/animation-generator` (on `unraid-nas`,
  via `/mnt/user/ai -> ../ssd-pool/ai`) mounts to
  `/workspace/animation-generator` in
  `homelab-stacks/stacks/unraid-nas/ai/compose.yaml`.

## Configuration & Environment
- **Networking & Remote Control:** Exposes `AGY_PORT=4400` (auth proxy),
  `AGY_HUB_PORT=4402` (`agy --hub`), and `4405` (translation proxy), using
  `RC_NAME` and `AUTH_PASSWORD`. `ENABLE_REMOTE_CONTROL` (default `true`;
  accepts `true`/`1`/`yes`/`on`) runs `--remote-control --remote-control-name`
  `"$INSTANCE_NAME"` alongside `--hub --hub-port "$AGY_HUB_PORT"` (commit
  `03b8f3a`) for mobile app connections while preserving the proxy, `/v1` API,
  sidecars, and `/__auth/google` (see `README.md`). `ENABLE_IDE` (`8080`,
  `code-server`) and `ENABLE_TERMINAL` (`7681`, `ttyd`) default to `true` with
  UI shortcuts.
- **Privacy & Telemetry:** `BLOCK_TELEMETRY=true` (default) sinkholes Google
  telemetry to `0.0.0.0` via `/etc/hosts` and sets OpenTelemetry opt-out flags.
- **Storage, Auth & Sandboxing:** Auth initializes via `setup` with mounted
  `~/.gemini`; `entrypoint.sh` creates `$GEMINI_DIR/config/projects/` and
  purges stale CSRF tokens. State (`antigravity_state.pbtxt`,
  `installation_uuid`, migrations) and `cli.log` live in
  `$GEMINI_DIR/antigravity-cli/`. Because `agy >= 1.5.32` redacts `csrfToken` in
  `window.__APP_CONFIG__`, `proxy/lib/hub-auth.js`, `proxy/auth-proxy.js`,
  `proxy/sidecar-manager.js`, `proxy/lib/quota.js`, and
  `proxy/lib/openai-api.js` read it from
  `~/.gemini/antigravity-cli/daemon/hub_<port>.json`. Sandbox defaults:
  `enableTerminalSandbox: true`, `nonWorkspaceFiles: ALLOW`,
  `autoExecutionPolicy: CASCADE_COMMANDS_AUTO_EXECUTION_PROCEED_IN_SANDBOX`.

## Auth Proxy & Gateway (`proxy/auth-proxy.js`)
- **Security & Sessions:** `proxy/lib/security.js` enforces 256-bit tokens,
  16 KB body limit, path traversal defense, and security headers.
  `POST /__auth/login` sets `HttpOnly` `antigravity_session` (30-day TTL) with
  per-IP rate limiting (5 attempts/min, 5m lockout). `SessionStore`
  (`proxy/lib/session.js`) persists SHA-256 token hashes and a salted
  `AUTH_PASSWORD` fingerprint in `~/.gemini/config/gateway_sessions.json`
  (atomic `0600` writes, mtime/size reload,
  `GATEWAY_SESSIONS_FILE`/`GEMINI_CONFIG_DIR` overrides) so password changes
  invalidate existing sessions.
- **Google OAuth & Logout:** `GoogleAuthManager` (`proxy/lib/google-auth.js`)
  drives `agy --hub` Connect-RPC endpoints (`HasAuthToken`, `Login`,
  `GetLoginSession`, `SwitchLoginToAuthCode`, `SubmitLoginAuthCode`,
  `CancelLogin`) with CSRF discovery, single 401/403 retry, deduplicated
  concurrent starts, `openBrowser: false`, and code extraction from raw codes
  or `https://antigravity.google/oauth-callback?code=...`. In-SPA `AuthLogout`
  over `/connect-websocket` invalidates cache before/after `await fetch(...)`
  in `proxy/lib/proxy.js` and scans for `[data-testid="onboarding-brand-shell"]`
  in `proxy/lib/ui-injection.js` (250ms DOM / 1500ms fetch throttles).
- **Streaming & Protocol:** Forces `useWebSocket=true` on `/` and `/c/...`, sets
  `X-Accel-Buffering: no`, flushes headers immediately, preserves gRPC trailers
  (`TE: trailers`, `Trailer`, `grpc-status`), and suppresses upstream TCP RST.
- **Endpoints & Mobile Gateway:** Serves unauthenticated `/status`
  (`200`/`503`), glassmorphic UI (`renderPageLayout`), and `/models`
  (`~/.gemini/config/custom_models.json`). `/gateway/v1` uses bearer auth
  decoupled from cookies, hybrid polling (60s passive, 2s burst for 10s), and
  immediate turn-completion pushes.
- **OpenAI-Compatible API & Keys:** `proxy/lib/api-keys-manager.js`, `/api-keys`
  UI (`proxy/lib/pages.js`), and a sidebar shortcut manage hashed keys.
  `proxy/lib/openai-api.js` serves `GET /v1/models` and `/v1/chat/completions`,
  routing `antigravity/<workspace-slug>/<model-id>` (or
  `X-Antigravity-Project`) with SSE `: keepalive`, `transcript_full.jsonl`
  extraction, and auto-archiving. `waitForConversationIdle` polls descendants
  recursively via `ListConversations` plus 8000ms `DEFAULT_SUBAGENT_SETTLE_MS`;
  `DEFAULT_TIMEOUT_MS` is 2,400,000 ms (40m).
- **UI Injection & Styling (`proxy/lib/ui-injection.js`, `proxy/custom.css`):**
  Passes `/compiled_tailwind.css`, `/jetbox.css`, and `/main.js` unmodified
  (dropped duplicate stylesheet and `<title>` rewrites in `proxy/lib/proxy.js`).
  `ui-injection.js` keeps only the `autocapitalize="sentences"` guard,
  `AuthLogout` onboarding scan, `syncSidebarHeaderWidth()`, and
  `#agy-injected-tools-group` below `group/plugin-row` /
  `[data-testid="plugin-nav-items"]` (native tokens `text-foreground`,
  `px-2.5 py-1.5 gap-2`, `--text-base`). `INJECTED_UI_STYLES` hides IDE/Terminal
  below `max-width: 639px`. `proxy/custom.css` (inlined as
  `<style id="agy-custom-css">`, mirrored in `/usr/local/bin/`) keeps only
  right-aligned sidebar header rules (`--agy-sidebar-width`, 256px) and the
  temporary `.animate-shimmer-text` sweep fix (`display: contents !important`,
  `animation: none !important`, `transform: none !important`, `mask-position`
  sweep, `prefers-reduced-motion`/`.no-animations` preserved; verify on port
  4402 or binary before removing). Removed foldable split/UA/Enter-key
  overrides, viewport/height/padding rewrites, DnD/touch-action CSS, and both
  `#root` height overrides (commit `e78f327`; `tests/test-custom-ui.js`
  enforces `!css.includes('#root')`).

## Translation Proxy, Custom Models & Transcoding
- **Activation & Routing (`proxy/translation-proxy.js`):** Native streaming
  Connect-RPC Protobuf transcoder for Anthropic/OpenAI (no LiteLLM), enabled
  only when custom models are configured. Placeholders `M500`-`M649` return
  `null` so built-in models route upstream when Astra is active.
- **Tier Overrides (`proxy/lib/config.js`):** `DEFAULT_TIER_MODELS` sets
  `pro=gemini-4-neon-high`, `flash=gemini-4-neon-medium`, and
  `flashLite=gemini-helium-medium`, overridable via `TIER_MODEL_PRO`,
  `TIER_MODEL_FLASH`, and `TIER_MODEL_FLASH_LITE`. `translation-proxy.js` calls
  `getTierModelCandidates()` after custom model injection and rewrites
  `tieredModelIds.pro` in `fetchAvailableModels` to any model ID in
  `data.models`. `proxy/lib/pages.js` (`getTierModelMap()`) renders live tiers
  on `/sidecars`.
- **Dynamic Token Limits (`proxy/lib/models-manager.js`,
`translation-proxy.js`):**
  Commit `fd93092` discovers custom model token limits dynamically from
  provider endpoints in parallel with upstream `fetchAvailableModels` (replacing
  the hardcoded 128K `maxTokens` limit that forced early context compaction).
  Precedence: live > persisted > provider default > generic default
  (`DEFAULT_MAX_TOKENS=128000`, `DEFAULT_MAX_OUTPUT_TOKENS=64000`, bumped from
  8192); thinking variants inherit parent limits. Official OpenAI endpoints
  (`api.openai.com` / `*.openai.com` with `type !== 'anthropic'`) default to
  1,000,000 input and 64,000 output via `OPENAI_DEFAULT_MAX_TOKENS` /
  `OPENAI_DEFAULT_MAX_OUTPUT_TOKENS` without baking into `custom_models.json`.
  `refreshModelLimits()` uses a 60s TTL cache, 3s timeout, in-flight
  deduplication, stale-on-error retention, and generation-guarded invalidation
  on `saveProvider()` / `deleteProvider()`. Request-time output tokens pass
  `generationConfig.maxOutputTokens || 4096` upstream (bumped to
  `Math.max(maxTokens, budgetTokens + 4096)` for Anthropic thinking in
  `proxy/lib/transcoder.js`).
- **Grouped Thinking & Injection:** `proxy/lib/models-manager.js` collapses
  multi-variant models into `custom-<type>-<id>-<level>` (`groupedModels`:
  `low`/`medium`/`high`) and preserves `custom-*` IDs with `models/` in
  `normalizeModelLookupKey`. `injectAvailableModels` (`translation-proxy.js`)
  and `injectCustomModels` (`proxy/lib/proxy.js`) key `data.models` and
  `agentModelSorts` by `modelId`, merge `groupedModels`, upgrade legacy
  `MODEL_PLACEHOLDER_M*` IDs in-place, track non-custom `existingEnums` via
  `isExistingCustomModel`, propagate `iconDetails`, and live-sync renamed
  `label` values in `clientModelConfigs` and `clientModelSorts`.
- **Orchestrator Roles:** `ModelsManager.getOrchestratorRoleIds()` strips
  `-(low|medium|high|xhigh|max)` (`EFFORT_SUFFIX_REGEX`) for enabled custom
  models. `proxy/lib/proxy.js` intercepts `GetMendelFlags` over HTTP
  (`proxyWebRequest`) and `/connect-websocket`
  (`handleWebSocketUpstreamMessage`) via `injectOrchestratorModelRoles()`,
  appending custom base IDs to `orchestrators` and `executors` after defaults.
- **Model Dismissal (`hiddenModels`):** `proxy/lib/models-manager.js` persists
  per-provider `hiddenModels` outside `provider.models`, excluding them from
  injection, lookup, grouping, orchestrator roles, and `hasEnabledModels()`.
  `saveProvider()` preserves `existing.hiddenModels` when omitted, normalizes
  via `normalizeHiddenModels()` (trim, dedupe, drop non-strings/empties,
  exclude IDs in `models`), and omits empty arrays. Shared
  `reconcileFetchedModels(currentModels, currentHiddenIds, fetchedModels)`
  (also embedded in `proxy/lib/pages.js`) preserves edits on retained models,
  skips hidden IDs (`skippedHiddenCount`), adds new ones (`addedCount`), and
  prunes unavailable IDs from both lists (`removedCount`, `removedHiddenCount`).
  `/models` uses `hideModel`/`unhideModel`, a collapsible Hidden Models UI
  (Restore / Restore All), and guards non-JSON responses
  (`data.raw !== undefined`).
- **Model Icons (`proxy/lib/model-icons.js`):** Built-in 24x24 SVG data-URI
  presets (`gemini`, `claude`, `chatgpt` with `uri`/`darkUri`, `qwen`) plus
  validators matching Antigravity frontend `Z1`/`yyd` rules.
  `models-manager.js` persists provider `icon` (preserved on partial updates,
  cleared with `""`) and per-model overrides (including `'none'`), falls back
  whitespace-only `label` to `model.id`, and emits `iconDetails` without
  credentials. `/models` (`pages.js`) adds `MODEL_ICON_PRESETS` pickers,
  `type="text" inputmode="url"` custom inputs, live previews, inline editable
  labels, and serialized validators.
- **Transcoding & Schema Normalization (`proxy/lib/transcoder.js`):**
  `sanitizeToolCallArgs` coerces stringified booleans/integers, strips
  `ArtifactMetadata` outside `.gemini/antigravity-cli/brain/`
  (`UserFacing: false`), and defaults `Overwrite: true` on non-artifact
  `write_to_file`. `normalizeUsageMetadata` forwards real `usageMetadata`
  (`cachedContentTokenCount`, `thoughtsTokenCount`) for custom OpenAI Chat,
  Responses, and Anthropic models in `translateAndStream` and
  `translateAndGenerate`. `normalizeJsonSchema`, `geminiToolsToAnthropic`,
  `geminiToolsToOpenAI`, and `chatToolsToResponsesTools` (commit `e19ec82`)
  normalize ProtoJSON tool schemas to JSON Schema Draft 2020-12: coercing
  numeric string constraints (`maxItems`/`minItems`, `maxLength`/`minLength`,
  `maxProperties`/`minProperties`, `maxContains`/`minContains`,
  `minimum`/`maximum`, `exclusiveMinimum`/`exclusiveMaximum`, `multipleOf`, and
  snake_case) while dropping invalid values and `multipleOf <= 0`; handling
  `nullable` (including `anyOf`/`oneOf`), `$schema`,
  `propertyOrdering`/`property_ordering`, `TYPE_UNSPECIFIED`, boolean
  `exclusive*`, tuple `items`/`additionalItems`, empty
  enum/combinator/tuple arrays, deduplicated `required`,
  `unevaluatedItems`/`unevaluatedProperties`, `__proto__` safety, verbatim
  property names, and `parametersJsonSchema`/`parameters_json_schema`.

## Sidecar Management (`proxy/sidecar-manager.js`)
- **Supervisor Engine:** Replaces disabled Go `SidecarManager` in `agy --hub`
  with an authenticated `/sidecars` REST API and UI for background workers and
  5-field cron tasks (restart policies, `buildSidecarEnv`, `waitForUpstream()`,
  hub CSRF discovery).
- **Types:** *Standalone* (`~/.gemini/config/sidecars/<id>/sidecar.json`,
  toggled via `sidecars[id].enabled` in `~/.gemini/config/config.json`) and
  *Plugin* (`<plugin>/sidecars/<name>/sidecar.json`, namespaced
  `<plugin-name>/<sidecar-name>` with isolated `cwd`, prepended `PATH`,
  `PLUGIN` badge, and isolated config resets).

## Testing & Quality
- **Suite & Isolation:** Runs on Bun (`npm test` /
  `bun test ./tests/test-*.js`); never use `node --test`.
  `tests/test-custom-ui.js` covers UI injection and `proxy/custom.css`;
  `tests/test-hub-port.js` covers `ENABLE_REMOTE_CONTROL` (unset, `true`, `1`,
  `yes`, `on`, `false`, and spaced `INSTANCE_NAME` quoting). Clean up mock env
  vars and filesystem fixtures in `finally` blocks
  (`tests/test-sidecar-manager.js`, `tests/test-security.js`) to prevent
  CSRF/auth leakage.
