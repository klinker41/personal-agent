---
topic: antigravity-docker
category: project
tags: [project, antigravity-docker]
updated_at: 2026-12-26T07:32:35.127968+00:00
compacted_at: 2026-12-26T07:32:35.127968+00:00
compacted_bullets: 22
compacted_chars: 13196
confidence: 0.95
---

# Project: Antigravity-Docker

## Container Runtime, Build & CI/CD

- **Runtime Security:** Non-root `developer` via `gosu` (dynamic `PUID`/`PGID`,
  no passwordless sudo, `umask 0002` on `conversations/`, `brain/`,
  `annotations/`). SSH web terminal (`ttyd` via `HOST_SSH_DIR`) replaces
  `/var/run/docker.sock`.
- **CI/CD & Image Tags:** Jenkins job `antigravity-docker` on `unraid-nas`
  (`/mnt/user/docker/jenkins/home/jobs/antigravity-docker/config.xml`) builds
  `slim`/`full`, extracts `AGY_VERSION` (`docker run --rm --entrypoint agy
  jklinker/antigravity:slim --version | tr -d '[:space:]'`), pushes
  `jklinker/antigravity:{latest,slim,<AGY_VERSION>,<AGY_VERSION>-slim}`
  (legacy `jklinker/antigravity-docker:latest`), and triggers Komodo
  `DeployStack` for `nas-ai` (`antigravity` service).
- **Workspace Mounts:** `/mnt/user/ai/animation-generator` (`unraid-nas`, via
  `/mnt/user/ai -> ../ssd-pool/ai`) mounts to `/workspace/animation-generator`
  in `homelab-stacks/stacks/unraid-nas/ai/compose.yaml`.

## Configuration & Environment

- **Networking & Remote Control:** Ports `AGY_PORT=4400` (auth proxy),
  `AGY_HUB_PORT=4402` (`agy --hub`), and `4405` (translation proxy); `RC_NAME`,
  `AUTH_PASSWORD`. `ENABLE_REMOTE_CONTROL` (default `true`;
  `true`/`1`/`yes`/`on`) adds `--remote-control --remote-control-name
  "$INSTANCE_NAME"` alongside `--hub --hub-port "$AGY_HUB_PORT"` (`03b8f3a`),
  preserving proxy, `/v1` API, sidecars, and `/__auth/google`. `ENABLE_IDE`
  (`8080`, `code-server`) and `ENABLE_TERMINAL` (`7681`, `ttyd`) default to
  `true` with UI shortcuts.
- **Privacy & Telemetry:** `BLOCK_TELEMETRY=true` (default) sinkholes Google
  telemetry to `0.0.0.0` via `/etc/hosts` and sets OpenTelemetry opt-out flags.
- **Storage, Auth & Sandboxing:** Auth uses mounted `~/.gemini`; `entrypoint.sh`
  creates `$GEMINI_DIR/config/projects/` and purges stale CSRF tokens. State
  (`antigravity_state.pbtxt`, `installation_uuid`, migrations) and `cli.log`
  live in `$GEMINI_DIR/antigravity-cli/`. On `agy >= 1.5.32`, `csrfToken` is
  redacted in `window.__APP_CONFIG__`; `hub-auth.js`, `auth-proxy.js`,
  `sidecar-manager.js`, `quota.js`, and `openai-api.js` read
  `~/.gemini/antigravity-cli/daemon/hub_<port>.json`. Sandbox defaults:
  `enableTerminalSandbox: true`, `nonWorkspaceFiles: ALLOW`,
  `autoExecutionPolicy: CASCADE_COMMANDS_AUTO_EXECUTION_PROCEED_IN_SANDBOX`.

## Auth Proxy, Gateway & OpenAI API (`proxy/auth-proxy.js`)

- **Security & Sessions:** `proxy/lib/security.js` enforces 256-bit tokens,
  16 KB body limit, path-traversal defense, and security headers.
  `POST /__auth/login` sets `HttpOnly` `antigravity_session` (30d TTL) with
  per-IP rate limiting (5/min, 5m lockout). `SessionStore` (`session.js`)
  persists SHA-256 token hashes and a salted `AUTH_PASSWORD` fingerprint in
  `~/.gemini/config/gateway_sessions.json` (`0600` atomic writes, mtime/size
  reload; `GATEWAY_SESSIONS_FILE`/`GEMINI_CONFIG_DIR` overrides) so password
  changes invalidate sessions.
- **Google OAuth & Logout:** `GoogleAuthManager` (`google-auth.js`) drives
  `agy --hub` Connect-RPC (`HasAuthToken`, `Login`, `GetLoginSession`,
  `SwitchLoginToAuthCode`, `SubmitLoginAuthCode`, `CancelLogin`) with CSRF
  discovery, single 401/403 retry, deduped starts, `openBrowser: false`, and
  code extraction from raw codes or `antigravity.google/oauth-callback?code=`.
  In-SPA `AuthLogout` over `/connect-websocket` invalidates cache before/after
  `await fetch(...)` (`proxy.js`) and scans
  `[data-testid="onboarding-brand-shell"]` (`ui-injection.js`; 250ms DOM /
  1500ms fetch throttles).
- **Streaming & Gateway:** Forces `useWebSocket=true` on `/` and `/c/...`, sets
  `X-Accel-Buffering: no`, flushes headers immediately, preserves gRPC trailers
  (`TE: trailers`, `Trailer`, `grpc-status`), and suppresses upstream TCP RST.
  Serves unauthenticated `/status` (`200`/`503`), glassmorphic UI
  (`renderPageLayout`), and `/models` (`~/.gemini/config/custom_models.json`).
  `/gateway/v1` uses cookie-decoupled bearer auth, hybrid polling (60s passive,
  2s burst/10s), and immediate turn-completion pushes.
- **OpenAI API & Keys:** `ApiKeysManager` (`proxy/lib/api-keys-manager.js`)
  accepts `options?.filePath` (priority) or `options?.configPath` (default
  `/home/developer/.gemini/config/api_keys.json`), managed via `/api-keys`
  (`pages.js`) and a sidebar shortcut. `openai-api.js` serves `GET /v1/models`
  and `/v1/chat/completions`, routing `antigravity/<workspace-slug>/<model-id>`
  (or `X-Antigravity-Project`) with SSE `: keepalive`, `transcript_full.jsonl`
  extraction, and auto-archiving. `waitForConversationIdle` polls descendants
  via `ListConversations` + 8s `DEFAULT_SUBAGENT_SETTLE_MS`;
  `DEFAULT_TIMEOUT_MS` is 40m (2,400,000 ms).
- **UI Injection & CSS:** Passes `/compiled_tailwind.css`, `/jetbox.css`, and
  `/main.js` unmodified. `ui-injection.js` retains only the
  `autocapitalize="sentences"` guard, `AuthLogout` onboarding scan,
  `syncSidebarHeaderWidth()`, and `#agy-injected-tools-group` below
  `group/plugin-row` / `[data-testid="plugin-nav-items"]` (native tokens
  `text-foreground`, `px-2.5 py-1.5 gap-2`, `--text-base`).
  `INJECTED_UI_STYLES` hides IDE/Terminal below `639px`. `proxy/custom.css`
  (inlined `<style id="agy-custom-css">`, mirrored in `/usr/local/bin/`) keeps
  only right-aligned sidebar header rules (`--agy-sidebar-width`, 256px) and
  the temp `.animate-shimmer-text` sweep fix (`display: contents`,
  `animation: none`, `transform: none`, `mask-position`,
  `prefers-reduced-motion`/`.no-animations`; verify on port 4402 before
  removing). Foldable/viewport/DnD/padding overrides and `#root` height rules
  removed (`e78f327`; `test-custom-ui.js` asserts `!css.includes('#root')`).

## Translation Proxy, Custom Models & Transcoding

- **Routing & Tiers:** `translation-proxy.js` is a native streaming Connect-RPC
  Protobuf transcoder for Anthropic/OpenAI (no LiteLLM), enabled only with
  custom models; placeholders `M500`-`M649` return `null` so built-in models
  route upstream under Astra. `config.js` `DEFAULT_TIER_MODELS` sets
  `pro=gemini-4-neon-high`, `flash=gemini-4-neon-medium`,
  `flashLite=gemini-helium-medium` (env `TIER_MODEL_PRO`, `TIER_MODEL_FLASH`,
  `TIER_MODEL_FLASH_LITE`). `getTierModelCandidates()` rewrites
  `tieredModelIds.pro` in `fetchAvailableModels`; `getTierModelMap()` renders
  live tiers on `/sidecars`.
- **Dynamic Token Limits (`fd93092`):** Discovered from provider endpoints in
  parallel with `fetchAvailableModels`. Precedence: live > persisted > provider
  default > generic (`DEFAULT_MAX_TOKENS=128000`,
  `DEFAULT_MAX_OUTPUT_TOKENS=64000`); thinking variants inherit parent limits.
  Official OpenAI hosts (`api.openai.com` / `*.openai.com`,
  `type !== 'anthropic'`) default to 1,000,000 / 64,000 via
  `OPENAI_DEFAULT_MAX_TOKENS` / `OPENAI_DEFAULT_MAX_OUTPUT_TOKENS` (not
  persisted). `refreshModelLimits()` uses 60s TTL, 3s timeout, in-flight
  dedup, stale-on-error retention, and generation-guarded invalidation on
  save/delete. Output passes `generationConfig.maxOutputTokens || 4096`
  (`Math.max(maxTokens, budgetTokens + 4096)` for Anthropic thinking in
  `transcoder.js`).
- **Grouping, Injection & Roles (`models-manager.js`):** Collapses variants into
  `custom-<type>-<id>-<level>` (`groupedModels`: `low`/`medium`/`high`) and
  keeps `custom-*` IDs with `models/` in `normalizeModelLookupKey`.
  `injectAvailableModels`/`injectCustomModels` key `data.models` and
  `agentModelSorts` by `modelId`, merge `groupedModels`, upgrade legacy
  `MODEL_PLACEHOLDER_M*` in-place, track non-custom `existingEnums`, propagate
  `iconDetails`, and live-sync `label` in
  `clientModelConfigs`/`clientModelSorts`. `getOrchestratorRoleIds()` strips
  `-(low|medium|high|xhigh|max)` (`EFFORT_SUFFIX_REGEX`) for enabled custom
  models; `proxy.js` intercepts `GetMendelFlags` (HTTP and
  `/connect-websocket`) via `injectOrchestratorModelRoles()` to append base IDs
  to `orchestrators`/`executors` after defaults.
- **Thinking Levels & Basalt Folding:** Dynamic tiers (incl. `xhigh` / Extra
  High) wired through `models-manager.js`, `transcoder.js`,
  `translation-proxy.js`, and `pages.js`. `resolveModelThinkingLevels`
  precedence: live provider > persisted > model-ID inference (guards
  `m.reasoning.supported !== false`,
  `m.capabilities?.thinking?.supported !== false`). Default thinking level
  uses `normalizeThinkingLevel` (omitted if invalid/excluded; cleared when
  stale in `reconcileFetchedModels`), emitted as `defaultThinkingSuffix` in
  `getGroupedModels`/`mergeGroupedModels` with a `Default: Auto` dropdown in
  `pages.js`. Basalt adapter folding (`8d62306`) folds `parent`-linked
  `/v1/models` adapters into base thinking variants
  (`extractProviderDefaultThinkingLevel`, `deriveAdapterVariantMeta`,
  `normalizeAdapterVariants`, `foldProviderAdapterModels`,
  `resolveModelAdapterVariants`), preserving `adapterVariants` in
  `restorableModelCache`/submit payloads and badge labels.
- **Model Dismissal (`hiddenModels`):** Persisted per-provider outside
  `provider.models`; excluded from injection, lookup, grouping, orchestrator
  roles, and `hasEnabledModels()`. `saveProvider()` preserves omitted values,
  normalizes (trim, dedupe, drop invalid/present IDs), and omits empty arrays.
  Shared `reconcileFetchedModels(currentModels, currentHiddenIds,
  fetchedModels)` keeps edits, skips hidden IDs, adds new ones, and prunes
  unavailable IDs from both lists (refreshing Local in UI prunes models absent
  from basalt `/v1/models`). `/models` adds `hideModel`, `unhideModel`,
  collapsible Hidden Models UI (Restore / Restore All), and non-JSON guards
  (`data.raw !== undefined`).
- **Model Icons (`proxy/lib/model-icons.js`):** 6 `MODEL_ICON_PRESETS` (24x24
  SVG data URIs: `gemini`, `claude`, `chatgpt` with `uri`/`darkUri`, `qwen`,
  and MIT lobe-icons `muse` `e4c496b` and `mistral` `3cebf33`) plus validators
  matching frontend `Z1`/`yyd` rules; `INVALID_ICON_ERROR` is dynamic.
  `models-manager.js` persists provider `icon` (preserved on partial update,
  cleared with `""`) and per-model overrides (incl. `'none'`), falls back blank
  `label` to `model.id`, and emits credential-free `iconDetails`. `/models`
  provides pickers, `type="text" inputmode="url"` inputs, live previews, and
  inline editable labels. Reference `qwen`/`muse`/`mistral` in
  `custom_models.json` once deployed.
- **Transcoding & Schema (`proxy/lib/transcoder.js`):**
  `sanitizeToolCallArgs` coerces stringified booleans/ints, strips
  `ArtifactMetadata` outside `.gemini/antigravity-cli/brain/` (`UserFacing:
  false`), and defaults `Overwrite: true` on non-artifact `write_to_file`.
  `normalizeUsageMetadata` forwards `usageMetadata` (`cachedContentTokenCount`,
  `thoughtsTokenCount`) for custom OpenAI Chat, Responses, and Anthropic models
  in `translateAndStream`/`translateAndGenerate`. JSON Schema normalization
  (`e19ec82`: `normalizeJsonSchema`, `geminiToolsToAnthropic`,
  `geminiToolsToOpenAI`, `chatToolsToResponsesTools`) outputs Draft 2020-12:
  coerces numeric string constraints (`min`/`maxItems`, `min`/`maxLength`,
  `min`/`maxProperties`, `min`/`maxContains`, `minimum`/`maximum`,
  `exclusiveMinimum`/`Maximum`, `multipleOf`, plus snake_case; drops invalid
  and `multipleOf <= 0`), handles `nullable` (incl. `anyOf`/`oneOf`),
  `$schema`, `propertyOrdering`/`property_ordering`, `TYPE_UNSPECIFIED`, boolean
  `exclusive*`, tuple `items`/`additionalItems`, empty
  enum/combinator/tuple arrays, deduped `required`,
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

- **Runner & Coverage:** Bun only (`npm test` / `bun test ./tests/test-*.js`);
  never `node --test`. `test-custom-ui.js` covers UI injection/`custom.css`;
  `test-hub-port.js` covers `ENABLE_REMOTE_CONTROL` (unset, `true`, `1`,
  `yes`, `on`, `false`) and spaced `INSTANCE_NAME` quoting;
  `test-models-manager.js` and `test-models-page.js` (plus `README.md`) cover
  icon presets.
- **Isolation:** Clean up mock env vars and fixtures in `finally` blocks
  (`test-sidecar-manager.js`, `test-security.js`) to prevent CSRF/auth
  leakage. When spawning `auth-proxy.js` (e.g., `test-hub-auth.js`), override
  `GEMINI_CONFIG_DIR`, `GEMINI_RUNTIME_DIR`, and `WORKSPACE_DIR` with temp dirs
  and await exit before cleanup to avoid mutating live `api_keys.json` or
  `gateway_sessions.json`.
