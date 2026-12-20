---
topic: antigravity-docker
category: project
tags: [project, antigravity-docker]
updated_at: 2026-12-20T07:01:33.165718+00:00
compacted_at: 2026-12-19T07:31:59.431811+00:00
compacted_bullets: 21
compacted_chars: 9431
confidence: 0.95
---

# Project: Antigravity-Docker

## Container Runtime, Build & CI/CD
- **Runtime Security:** Headless image runs non-root `developer` via `gosu`
  (dynamic `PUID`/`PGID`, no passwordless sudo, `umask 0002` on
  `conversations/`, `brain/`, and `annotations/`). SSH web terminal (`ttyd`
  via `HOST_SSH_DIR`) replaces `/var/run/docker.sock` mounting.
- **CI/CD & Image Tags:** Jenkins job `antigravity-docker` on `unraid-nas`
  (`/mnt/user/docker/jenkins/home/jobs/antigravity-docker/config.xml`) builds
  `slim` and `full` targets, extracts `AGY_VERSION` via
  `docker run --rm --entrypoint agy jklinker/antigravity:slim --version |`
  `tr -d '[:space:]'`, pushes
  `jklinker/antigravity:{latest,slim,<AGY_VERSION>,<AGY_VERSION>-slim}` (legacy
  `jklinker/antigravity-docker:latest`), and triggers Komodo `DeployStack` for
  `nas-ai` (`antigravity` service).

## Configuration & Environment
- **Networking & Services:** Exposes `AGY_PORT=4400` (auth proxy),
  `AGY_HUB_PORT=4402` (`agy --hub`), and port `4405` (translation proxy), using
  `RC_NAME` and `AUTH_PASSWORD`. On `agy >= 1.5.32`, `entrypoint.sh` must not
  pass `--remote-control` or `--remote-control-name` with `--hub`. `ENABLE_IDE`
  (`8080`, `code-server`) and `ENABLE_TERMINAL` (`7681`, `ttyd`) default to
  `true` with UI shortcuts.
- **Privacy & Telemetry:** `BLOCK_TELEMETRY=true` (default) sinkholes Google
  telemetry to `0.0.0.0` via `/etc/hosts` and sets OpenTelemetry opt-out flags.
- **Storage, Auth & Sandboxing:** Auth initializes via `setup` with mounted
  `~/.gemini`. `entrypoint.sh` creates `$GEMINI_DIR/config/projects/` and
  purges stale CSRF tokens. State (`antigravity_state.pbtxt`,
  `installation_uuid`, migrations) and `cli.log` live in
  `$GEMINI_DIR/antigravity-cli/`. Because `agy >= 1.5.32` redacts `csrfToken` in
  `window.__APP_CONFIG__`, `proxy/auth-proxy.js`, `proxy/sidecar-manager.js`,
  `proxy/lib/quota.js`, and `proxy/lib/openai-api.js` read it from
  `~/.gemini/antigravity-cli/daemon/hub_<port>.json`. Sandbox defaults:
  `enableTerminalSandbox: true`, `nonWorkspaceFiles: ALLOW`,
  `autoExecutionPolicy: CASCADE_COMMANDS_AUTO_EXECUTION_PROCEED_IN_SANDBOX`.

## Auth Proxy & Gateway (`proxy/auth-proxy.js`)
- **Security & Protocol:** `proxy/lib/security.js` enforces dynamic 256-bit
  session tokens, in-memory cleanup, IP rate-limiting on `/__auth/login`,
  16 KB body limit, path traversal defense, and security headers. Forces
  `useWebSocket=true` on `/` and `/c/...`, sets `X-Accel-Buffering: no`,
  flushes headers immediately, preserves gRPC trailers (`TE: trailers`,
  `Trailer`, `grpc-status`), and suppresses upstream TCP RST.
- **Endpoints & Mobile Gateway:** Serves unauthenticated `/status`
  (`200`/`503`), glassmorphic UI (`renderPageLayout`), and `/models`
  (`~/.gemini/config/custom_models.json`). `/gateway/v1` uses bearer auth
  decoupled from cookies, hybrid polling (60s passive, 2s burst for 10s), and
  immediate turn-completion pushes to clear spinners.
- **OpenAI-Compatible API & Keys:** `proxy/lib/api-keys-manager.js`, `/api-keys`
  UI (`proxy/lib/pages.js`), and a sidebar shortcut (`ui-injection.js`) manage
  hashed keys. `proxy/lib/openai-api.js` serves `GET /v1/models` and
  `/v1/chat/completions`, routing `antigravity/<workspace-slug>/<model-id>` (or
  `X-Antigravity-Project`), with SSE `: keepalive`, `transcript_full.jsonl`
  extraction, and auto-archiving. `waitForConversationIdle` polls descendants
  recursively via `ListConversations` plus an 8000ms
  `DEFAULT_SUBAGENT_SETTLE_MS` window; `DEFAULT_TIMEOUT_MS` is 2,400,000 ms
  (40m).
- **UI Injection & Styling (`proxy/lib/ui-injection.js`, `proxy/custom.css`):**
  - *Assets & Sidebar:* Passes upstream `/compiled_tailwind.css`,
    `/jetbox.css`, `/main.js` unmodified; serves/inlines `proxy/custom.css` as
    `<style id="agy-custom-css">` (mirrored in `/usr/local/bin/`).
    `tryInjectSidebar` walks from `data-testid="plugins-button"` via
    `findColumnContainerItem()` to the child of
    `[data-testid="sidebar-navigation-items"]` (or `.flex-col`) and inserts
    `#agy-injected-tools-group` below `group/plugin-row` /
    `[data-testid="plugin-nav-items"]`, matching native tokens
    (`text-foreground`, `px-2.5 py-1.5 gap-2`, `--text-base`,
    `--text-base--line-height`).
  - *Split-Pane & Foldables:* `syncSidebarWidth()` styles
    `[data-testid="sidebar-split"] > [data-split-sized]` (not `.contents`).
    Foldable CSS matches
    `:is([data-testid="sidebar-split"],`
    `div[style*="container-type"]):has([data-testid="sidebar-sash"])`. In
    unfolded 50/50 mode, `handleUnfoldedEnterKeyDownCapture` sets
    `shiftKey = true` on unmodified `Enter` in Lexical inputs, preserving
    `Enter` in typeahead menus (`aria-expanded="true"` or
    `[aria-label="Typeahead menu"]`) and `<input>` elements.
  - *`agy` 1.6.0 Viewport Cleanup (commit `636eda6`):* Upstream now ships the
    viewport meta tag, sets `overscroll-behavior: none` on `html`/`body`/
    `#root`, handles inline keyboard viewport resizing, and reserves bottom
    safe-area padding on the agent-input-box wrapper. Removed viewport meta
    rewriting (`proxy/lib/proxy.js`), dynamic height/bottom-padding injection
    (`proxy/lib/ui-injection.js`), and fixed page-height/input-box padding
    overrides (`proxy/custom.css`) that pushed the Chrome mobile bar
    off-screen. Retained fold detection, scroll-input-into-view, sidebar/input
    scroll spacing (using browser safe-area values directly), and the shimmer
    override.
  - *Shimmer Override:* Temporary `@keyframes agy-shimmer-text-sweep` fix
    (`proxy/custom.css` section 6, `tests/test-custom-ui.js`, commit `59ee2cf`)
    for counter-translating `.shimmer-text-mask`/`.shimmer-text-track`: sets
    `display: contents !important`, `animation: none !important`, and
    `transform: none !important`; sweeps `mask-position` (`100% 0` to `0% 0`
    over 68% of 1.9s loop); preserves `prefers-reduced-motion: reduce` and
    `.no-animations`. Still retained in `agy` 1.6.0 (verify on port 4402 or
    binary before removing).

## Translation Proxy & Transcoding
- **Activation & Routing (`proxy/translation-proxy.js`):** Native streaming
  Connect-RPC Protobuf transcoder for Anthropic/OpenAI (no LiteLLM), enabled
  only when custom models are configured. Placeholders `M500`-`M649` return
  `null` so built-in models route upstream when Astra is active.
- **Tier Overrides (`proxy/lib/config.js`):** Single-source
  `DEFAULT_TIER_MODELS` sets `pro=gemini-4-neon-high`,
  `flash=gemini-4-neon-medium`, and `flashLite=gemini-helium-medium`,
  overridable via `TIER_MODEL_PRO`, `TIER_MODEL_FLASH`, and
  `TIER_MODEL_FLASH_LITE`. `translation-proxy.js` calls
  `getTierModelCandidates()` after custom model injection; `proxy/lib/pages.js`
  (`getTierModelMap()`) renders live resolved tiers on `/sidecars`.
- **Custom & Grouped Thinking Models:** Collapses multi-variant models (e.g.,
  Strata's Qwen 4 35B) into Antigravity's Thinking picker via
  `custom-<type>-<id>-<level>`. `proxy/lib/models-manager.js` emits
  `groupedModels` (`low`/`medium`/`high`) and preserves `custom-*` IDs with
  `models/` in `normalizeModelLookupKey`. `injectAvailableModels`
  (`translation-proxy.js`) and `injectCustomModels` (`proxy/lib/proxy.js`) key
  `data.models` and `agentModelSorts` by `modelId`, merge `groupedModels`,
  upgrade legacy `MODEL_PLACEHOLDER_M*` IDs in-place, and track non-custom
  `existingEnums` via `isExistingCustomModel`.
- **Orchestrator Model Roles:** `ModelsManager.getOrchestratorRoleIds()` strips
  `-(low|medium|high|xhigh|max)` (`EFFORT_SUFFIX_REGEX`) for enabled custom
  models. `proxy/lib/proxy.js` intercepts `GetMendelFlags` over HTTP
  (`proxyWebRequest`) and `/connect-websocket`
  (`handleWebSocketUpstreamMessage`) via `injectOrchestratorModelRoles()`,
  appending custom base IDs to `orchestrators` and `executors` after built-in
  defaults.
- **Transcoding (`proxy/lib/transcoder.js`):** `sanitizeToolCallArgs` coerces
  stringified booleans/integers, strips `ArtifactMetadata` outside
  `.gemini/antigravity-cli/brain/` (`UserFacing: false`), and defaults
  `Overwrite: true` on non-artifact `write_to_file`. `normalizeUsageMetadata`
  forwards real `usageMetadata` (including `cachedContentTokenCount` and
  `thoughtsTokenCount`) for custom OpenAI Chat, Responses, and Anthropic models
  in `translateAndStream` and `translateAndGenerate`.

## Sidecar Management (`proxy/sidecar-manager.js`)
- **Supervisor Engine:** Replaces disabled Go `SidecarManager` in
  `agy --hub`, providing an authenticated `/sidecars` REST API and UI for
  background workers and 5-field cron tasks (restart policies,
  `buildSidecarEnv`, `waitForUpstream()`, hub CSRF discovery).
- **Types:** *Standalone* (`~/.gemini/config/sidecars/<id>/sidecar.json`,
  toggled via `sidecars[id].enabled` in `~/.gemini/config/config.json`) and
  *Plugin* (`<plugin>/sidecars/<name>/sidecar.json`, namespaced
  `<plugin-name>/<sidecar-name>` with isolated `cwd`, prepended `PATH`,
  `PLUGIN` badge, and isolated config resets).

## Testing & Quality
- **Suite & Isolation:** Runs on Bun (`npm test` /
  `bun test ./tests/test-*.js`); never use `node --test`. Covers UI injection
  and `proxy/custom.css` in `tests/test-custom-ui.js`. Clean up mock env vars
  and filesystem fixtures in `finally` blocks (`tests/test-sidecar-manager.js`,
  `tests/test-security.js`) to prevent CSRF/auth leakage.

- The `antigravity` container bind-mounts `/mnt/user/ai/animation-generator` (on
`unraid-nas`, resolved via `/mnt/user/ai -> ../ssd-pool/ai`) to
`/workspace/animation-generator`, declared in
`homelab-stacks/stacks/unraid-nas/ai/compose.yaml`.
