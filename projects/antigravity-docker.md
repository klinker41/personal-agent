---
topic: antigravity-docker
category: project
tags: [project, antigravity-docker]
updated_at: 2026-12-18T07:01:17.461719+00:00
compacted_at: 2026-12-17T07:30:54.253533+00:00
compacted_bullets: 23
compacted_chars: 10844
confidence: 0.95
---

# Project: Antigravity-Docker

## Container Runtime, Build & CI/CD
- **Runtime Security:** Headless image runs non-root `developer` via `gosu`
  (dynamic `PUID`/`PGID`, no passwordless sudo, `umask 0002` on
  `conversations/`, `brain/`, and `annotations/`). Replaces
  `/var/run/docker.sock` mounting with an SSH web terminal (`ttyd` via
  `HOST_SSH_DIR`) for host commands.
- **CI/CD & Image Tags:** Jenkins job `antigravity-docker` on `unraid-nas`
  (`/mnt/user/docker/jenkins/home/jobs/antigravity-docker/config.xml`) builds
  `slim` and `full` multi-stage targets, extracts `AGY_VERSION` via
  `docker run --rm --entrypoint agy jklinker/antigravity:slim --version |`
  `tr -d '[:space:]'`, pushes `jklinker/antigravity:{latest,slim,<AGY_VERSION>,`
  `<AGY_VERSION>-slim}` (legacy `jklinker/antigravity-docker:latest`), and
  triggers Komodo `DeployStack` for `nas-ai` (`antigravity` service).

## Configuration & Environment
- **Networking & Services:** Exposes `AGY_PORT=4400` (auth proxy),
  `AGY_HUB_PORT=4402` (`agy --hub`), and port 4405 (translation proxy),
  configured via `RC_NAME` and `AUTH_PASSWORD`. On `agy >= 1.5.32`,
  `entrypoint.sh` must not pass `--remote-control` or `--remote-control-name`
  alongside `--hub`. `ENABLE_IDE` (port 8080 `code-server`) and
  `ENABLE_TERMINAL` (port 7681 `ttyd`) default to `true` with UI shortcuts.
- **Privacy & Telemetry:** `BLOCK_TELEMETRY=true` (default) sinkholes Google
  telemetry to `0.0.0.0` via `/etc/hosts` and sets OpenTelemetry opt-out flags.
- **Storage, Auth & Sandboxing:** Auth initializes via `setup` with mounted
  `~/.gemini`. `entrypoint.sh` creates `$GEMINI_DIR/config/projects/` and
  purges stale CSRF tokens. Runtime state (`antigravity_state.pbtxt`,
  `installation_uuid`, migrations) and `cli.log` live in
  `$GEMINI_DIR/antigravity-cli/`. Because `agy --hub` (1.5.32+) redacts
  `csrfToken` in `window.__APP_CONFIG__`, `proxy/auth-proxy.js`,
  `proxy/sidecar-manager.js`, `proxy/lib/quota.js`, and
`proxy/lib/openai-api.js`
  read the hub CSRF/session token from
  `~/.gemini/antigravity-cli/daemon/hub_<port>.json` instead of scraping HTML.
  Sandbox defaults: `enableTerminalSandbox: true`, `nonWorkspaceFiles: ALLOW`,
  `autoExecutionPolicy: CASCADE_COMMANDS_AUTO_EXECUTION_PROCEED_IN_SANDBOX`.

## Auth Proxy & Gateway (`proxy/auth-proxy.js`)
- **Security & Protocol Proxy:** Hardened via `proxy/lib/security.js` with
  dynamic 256-bit session tokens, in-memory cleanup, IP rate-limiting on
  `/__auth/login`, 16 KB body limit, path traversal defense, and security
  headers. Enforces `useWebSocket=true` on root and `/c/...`, sets
  `X-Accel-Buffering: no`, flushes headers immediately, preserves gRPC
  streaming headers (`TE: trailers`, `Trailer`, `grpc-status`), and suppresses
  upstream TCP RST on socket cleanup.
- **Endpoints, UI & Mobile Gateway:** Exposes unauthenticated `/status`
  (`200`/`503`), cosmic glassmorphic UI (`renderPageLayout`), and `/models`
  provider manager (`~/.gemini/config/custom_models.json`). Mobile Gateway
  (`/gateway/v1`) uses bearer token auth decoupled from browser cookies, hybrid
  polling (60s passive, 2s burst for 10s), and immediate turn-completion pushes
  to clear UI spinners.
- **OpenAI-Compatible API & Key Management:** Hashed API keys managed via
  `proxy/lib/api-keys-manager.js`, `/api-keys` UI (`proxy/lib/pages.js`:
  generate, label, revoke), and a sidebar shortcut (`ui-injection.js`).
  `proxy/lib/openai-api.js` exposes `GET /v1/models` and
  `/v1/chat/completions`, routing via `antigravity/<workspace-slug>/<model-id>`
  (with `X-Antigravity-Project` header fallback), with SSE `: keepalive`
  streaming, `transcript_full.jsonl` extraction, and auto-archiving.
  `waitForConversationIdle` uses descendant-aware polling (recursively checking
  `ListConversations` across children/grandchildren plus an 8000ms
  `DEFAULT_SUBAGENT_SETTLE_MS` handoff window) so parent turns pausing for
  subagents do not return prematurely, and `DEFAULT_TIMEOUT_MS` is 2,400,000 ms
  (40 minutes) for long multi-stage agentic runs.
- **UI Injection & Styling (`proxy/lib/ui-injection.js`, `proxy/custom.css`):**
  - *Assets:* Passes upstream assets (`/compiled_tailwind.css`, `/jetbox.css`,
    `/main.js`) unmodified; serves `proxy/custom.css` at `/custom.css`, inlines
    it as `<style id="agy-custom-css">`, and mirrors it in `/usr/local/bin/`.
  - *Sidebar:* `tryInjectSidebar` locates `data-testid="plugins-button"`, walks
    up via `findColumnContainerItem()` to the direct child of
    `[data-testid="sidebar-navigation-items"]` (or `.flex-col`), and inserts
    `#agy-injected-tools-group` below `group/plugin-row` (and
    `[data-testid="plugin-nav-items"]` when present). Controls
    (`.agy-injected-btn`, `.agy-injected-tools-group`) match native sidebar
    tokens (`text-foreground`, `px-2.5 py-1.5 gap-2`, `--text-base`,
    `--text-base--line-height`).
  - *Split-Pane & Foldables:* `syncSidebarWidth()` targets
    `[data-testid="sidebar-split"]` and styles its `<div data-split-sized>`
    wrapper (not `<div class="contents">`). Foldable CSS matches
    `:is([data-testid="sidebar-split"],`
    `div[style*="container-type"]):has([data-testid="sidebar-sash"])`. In
    unfolded 50/50 mode, `handleUnfoldedEnterKeyDownCapture` intercepts
    capture-phase `keydown` and sets `shiftKey = true` on unmodified `Enter` in
    prompt inputs so Lexical inserts a line break instead of submitting,
    preserving normal `Enter` in typeahead menus (`aria-expanded="true"` or
    `[aria-label="Typeahead menu"]`) and single-line `<input>` elements.
  - *Shimmer Override:* Temporary `@keyframes agy-shimmer-text-sweep`
    workaround (`proxy/custom.css` section 6, `tests/test-custom-ui.js`, commit
    `59ee2cf`) for `agy`'s counter-translating `.shimmer-text-mask` /
    `.shimmer-text-track` regression: sets `display: contents !important`,
    `animation: none !important`, and `transform: none !important` on mask,
    track, and content, sweeps `-webkit-mask-position` / `mask-position` on
    `.animate-shimmer-text` (`100% 0` to `0% 0` over 68% of a 1.9s loop), and
    preserves `prefers-reduced-motion: reduce` and `.no-animations` fallbacks.
    Still needed as of `agy` 1.5.30 (verify via `compiled_tailwind.css` /
    `main.js` on port 4402 or the `agy` binary before removing).

## Translation Proxy & Transcoding
- **Activation & Routing (`proxy/translation-proxy.js`):** Native streaming
  Connect-RPC Protobuf transcoder to Anthropic and OpenAI endpoints (no
  LiteLLM), enabled by `entrypoint.sh` only when custom models are configured.
  Placeholders `M500`-`M649` return `null` immediately so built-in models
  (Claude, GPT-OSS) route upstream to Google when Astra is active.
- **Tier Overrides (`proxy/lib/config.js`):** Agent tier models (`pro`,
  `flash`, `flashLite`) use single-source `DEFAULT_TIER_MODELS` in
  `proxy/lib/config.js` (`pro=gemini-4-neon-xhigh`,
  `flash=gemini-4-neon-medium`, `flashLite=gemini-4-hydrogen-medium`),
  overridable via `TIER_MODEL_PRO`, `TIER_MODEL_FLASH`, and
  `TIER_MODEL_FLASH_LITE`. `proxy/translation-proxy.js` calls
  `getTierModelCandidates()` after injecting custom models in
  `injectAvailableModels()` so tiers can target custom models, and
  `proxy/lib/pages.js` (`getTierModelMap()`) renders live env-resolved tier
  models on `/sidecars` (Active Model Tiers header bar, resolved model chips on
  cards, and resolved labels in modal dropdowns).
- **Custom & Grouped Thinking Models:** Collapses multi-variant thinking models
  (e.g., Strata's Qwen 4 35B) into Antigravity's second-tier Thinking effort
  picker using `custom-<type>-<id>-<level>` IDs. In
  `proxy/lib/models-manager.js`, `getGroupedModels()` emits `groupedModels`
  (`displayName`, `supportedThinkingLevels` for `low`, `medium`, `high`) for
  enabled models, while `normalizeModelLookupKey` preserves `custom-*` IDs even
  when containing `models/`. In `proxy/translation-proxy.js` and
  `proxy/lib/proxy.js`, `injectAvailableModels` and `injectCustomModels` key
  `data.models` and `agentModelSorts` by `modelId`, merge `groupedModels`,
  upgrade legacy `MODEL_PLACEHOLDER_M*` IDs in-place, and track non-custom
  `existingEnums` via `isExistingCustomModel` to prevent enum collisions or
  duplication.
- **Orchestrator Model Roles:** `ModelsManager.getOrchestratorRoleIds()`
  (`proxy/lib/models-manager.js`) strips effort suffixes
  (`-(low|medium|high|xhigh|max)`) via `EFFORT_SUFFIX_REGEX` to return
  deduplicated base model IDs for enabled custom providers/models.
  `proxy/lib/proxy.js` intercepts `GetMendelFlags` over both HTTP
  (`proxyWebRequest`) and `/connect-websocket`
  (`handleWebSocketUpstreamMessage`) via `injectOrchestratorModelRoles()`,
  appending enabled custom base IDs to `orchestrators` and `executors` in the
  `orchestrator-model-roles` flag while preserving built-in defaults first.
- **Transcoding (`proxy/lib/transcoder.js`):** `sanitizeToolCallArgs`
  normalizes streaming and unary tool arguments, coercing stringified booleans
  and integers to native types, stripping `ArtifactMetadata` outside
  `.gemini/antigravity-cli/brain/` (forcing `UserFacing: false`), and
  defaulting `Overwrite: true` on non-artifact `write_to_file` calls when
  omitted. `normalizeUsageMetadata` (with `proxy/translation-proxy.js`)
  captures and forwards real token usage (`usageMetadata`, including
  `cachedContentTokenCount` and `thoughtsTokenCount`) for custom OpenAI Chat,
  OpenAI Responses, and Anthropic models on final SSE chunks
  (`translateAndStream`) and non-streaming responses (`translateAndGenerate`).

## Sidecar Management (`proxy/sidecar-manager.js`)
- **Supervisor Engine:** Custom supervisor replacing the disabled native Go
  `SidecarManager` in headless hub mode (`agy --hub`), providing an
  authenticated `/sidecars` REST API and UI for background workers and 5-field
  cron tasks. Manages restart policies, env injection (`buildSidecarEnv`),
  upstream polling (`waitForUpstream()`), and hub CSRF discovery.
- **Sidecar Types:**
  - *Standalone:* `~/.gemini/config/sidecars/<id>/sidecar.json`, toggled via
    `sidecars[id].enabled` in `~/.gemini/config/config.json`.
  - *Plugin:* `<plugin>/sidecars/<name>/sidecar.json`, namespaced as
    `<plugin-name>/<sidecar-name>`, with isolated `cwd`, prepended `PATH`,
    `PLUGIN` UI badge, and isolated config resets.

## Testing & Quality
- **Test Suite & State Isolation:** Runs on Bun (`npm test` /
  `bun test ./tests/test-*.js`); never use `node --test` since the gateway runs
  on Bun. Covers custom UI injection and `proxy/custom.css` in
  `tests/test-custom-ui.js`, and isolates state by cleaning up mock env vars
  and filesystem fixtures in `finally` blocks (`tests/test-sidecar-manager.js`,
  `tests/test-security.js`) to prevent CSRF or auth leakage between suites.

- DEFAULT_TIER_MODELS.pro (and TIER_MODEL_PRO default) in proxy/lib/config.js is
set to 'gemini-4-neon-high' instead of 'gemini-4-neon-xhigh'.
