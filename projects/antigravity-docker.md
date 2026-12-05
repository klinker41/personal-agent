---
topic: antigravity-docker
category: project
tags: [project, antigravity-docker]
updated_at: 2026-12-05T07:42:47.397889+00:00
compacted_at: 2026-12-05T07:42:47.397889+00:00
compacted_bullets: 20
confidence: 0.95
---

# Project: Antigravity-Docker

## Container Runtime, Build & CI/CD
- **Runtime Security:** Headless image runs non-root `developer` via `gosu`
  (dynamic `PUID`/`PGID`, disabled passwordless sudo, `umask 0002` across
  `conversations/`, `brain/`, and `annotations/`). Replaces
  `/var/run/docker.sock` mounting with an SSH web terminal (`ttyd` via
  `HOST_SSH_DIR`) for host commands.
- **CI/CD & Image Tags:** Jenkins job `antigravity-docker` on `unraid-nas`
  (`/mnt/user/docker/jenkins/home/jobs/antigravity-docker/config.xml`) builds
  `slim` and `full` multi-stage targets, extracts `AGY_VERSION` via
  `docker run --rm --entrypoint agy jklinker/antigravity:slim --version |
  tr -d '[:space:]'`, pushes
  `jklinker/antigravity:{latest,slim,<AGY_VERSION>,<AGY_VERSION>-slim}` (legacy
  `jklinker/antigravity-docker:latest`), and triggers a Komodo `DeployStack`
  call for `nas-ai` (`antigravity` service).

## Configuration & Environment
- **Networking & Services:** Exposes `AGY_PORT=4400` (auth proxy gateway),
  `AGY_HUB_PORT=4402` (`agy --remote-control --hub-port`), and port 4405
  (translation proxy), configured via `RC_NAME` and `AUTH_PASSWORD`. Auxiliary
  services `ENABLE_IDE` (port 8080 `code-server`) and `ENABLE_TERMINAL` (port
  7681 `ttyd`) default to `true` with UI shortcuts.
- **Privacy & Telemetry:** `BLOCK_TELEMETRY=true` (default) sinkholes Google
  telemetry to `0.0.0.0` via `/etc/hosts` and sets OpenTelemetry opt-out flags.
- **Storage & Sandboxing:** Auth initialized via `setup` subcommand with
  mounted `~/.gemini`. `entrypoint.sh` initializes project configs under
  `$GEMINI_DIR/config/projects/` and purges stale CSRF tokens. Runtime state
  (`antigravity_state.pbtxt`, `installation_uuid`, migrations) and `cli.log`
  reside in `$GEMINI_DIR/antigravity-cli/`. Sandbox defaults:
  `enableTerminalSandbox: true`, `nonWorkspaceFiles: ALLOW`, and
  `autoExecutionPolicy: CASCADE_COMMANDS_AUTO_EXECUTION_PROCEED_IN_SANDBOX`.

## Auth Proxy & Gateway (`proxy/auth-proxy.js`)
- **Security & Protocol Proxy:** Hardened via `proxy/lib/security.js` with
  dynamic 256-bit session tokens, in-memory cleanup, IP rate-limiting on
  `/__auth/login`, 16 KB body limit, path traversal defense, and security
  headers. Enforces `useWebSocket=true` on root and `/c/...` routes, sets
  `X-Accel-Buffering: no`, flushes headers immediately, preserves gRPC
  streaming headers (`TE: trailers`, `Trailer`, `grpc-status`), and suppresses
  upstream TCP RST packets on socket cleanup.
- **Endpoints, UI & Mobile Gateway:** Exposes unauthenticated `/status` health
  check (`200`/`503`), cosmic glassmorphic UI (`renderPageLayout`), and
  `/models` provider manager (`~/.gemini/config/custom_models.json`). Mobile
  Gateway (`/gateway/v1`) uses bearer token auth decoupled from browser cookies
  with hybrid polling (60s passive, 2s burst for 10s) and immediate turn
  completion pushes to clear UI spinners.
- **UI Injection & Styling (`proxy/lib/ui-injection.js`, `proxy/custom.css`):**
  - *Asset Injection:* Passes upstream Antigravity assets
    (`/compiled_tailwind.css`, `/jetbox.css`, `/main.js`) through unmodified
    while serving `proxy/custom.css` at `/custom.css`, inlining it into
    proxied HTML as `<style id="agy-custom-css">`, and mirroring it in
    `/usr/local/bin/`.
  - *Sidebar:* `tryInjectSidebar` targets `data-testid="plugins-button"`, walks
    up via `findColumnContainerItem()` to the direct child of
    `[data-testid="sidebar-navigation-items"]` (or `.flex-col` container), and
    inserts `#agy-injected-tools-group` below `group/plugin-row` (and
    `[data-testid="plugin-nav-items"]` when present) instead of inline beside
    Plugins. Injected controls (`.agy-injected-btn`,
    `.agy-injected-tools-group`) mirror redesigned native sidebar styling
    using `text-foreground`, `px-2.5 py-1.5 gap-2`, and `--text-base` /
    `--text-base--line-height` tokens.
  - *Split-Pane & Foldables:* `syncSidebarWidth()` targets
    `[data-testid="sidebar-split"]` and styles its inner
    `<div data-split-sized>` wrapper instead of `<div class="contents">`.
    Foldable split-pane CSS matches `:is([data-testid="sidebar-split"],
    div[style*="container-type"]):has([data-testid="sidebar-sash"])`. In
    unfolded (50/50 split) mode, `handleUnfoldedEnterKeyDownCapture` intercepts
    capture-phase `keydown` events and sets `shiftKey = true` on unmodified
    `Enter` in prompt inputs so the Lexical editor inserts a line break instead
    of submitting, preserving normal `Enter` for typeahead menus
    (`aria-expanded="true"` or `[aria-label="Typeahead menu"]`) and single-line
    `<input>` elements.
  - *Shimmer Override:* Temporary `@keyframes agy-shimmer-text-sweep`
    workaround for an upstream UI regression where counter-translating
    `.shimmer-text-mask` / `.shimmer-text-content` transforms caused active
    Working/Thinking status text to slide; neutralizes nested
    `.shimmer-text-mask`, `.shimmer-text-track`, and `.shimmer-text-content`
    wrappers (`display: contents !important`, `animation: none !important`,
    `transform: none !important`), sweeps `-webkit-mask-position` /
    `mask-position` directly on `.animate-shimmer-text` (`100% 0` to `0% 0`
    over 68% of a 1.9s loop), and preserves
    `@media (prefers-reduced-motion: reduce)` and `.no-animations` fallbacks.

## Translation Proxy & Transcoding
- **Activation & Routing (`proxy/translation-proxy.js`):** Native streaming
  transcoder (no LiteLLM) translating Connect-RPC Protobuf to Anthropic and
  OpenAI endpoints between the daemon and Google backend to map model tiers.
  Enabled by `entrypoint.sh` only when custom models are configured.
  Placeholders `M500`-`M649` return `null` immediately, routing built-in models
  (Claude, GPT-OSS) upstream to Google when Astra is active.
- **Tier Overrides (`TIER_MODEL_CANDIDATES`):** Defined in
  `proxy/translation-proxy.js`, mapping `pro` to `['gemini-4-neon-xhigh']`,
  `flash` to `gemini-4-neon-medium`, and `flashLite` to
  `gemini-4-hydrogen-medium`. Single source of truth for `fetchAvailableModels`
  proxy rewriting and the `/sidecars` UI (`proxy/lib/pages.js`), which displays
  an Active Model Tiers header bar, resolved model chips on sidecar cards, and
  resolved model labels in modal dropdowns.
- **Argument Transcoding (`proxy/lib/transcoder.js`):** `sanitizeToolCallArgs`
  normalizes tool arguments across streaming and unary calls, coercing
  stringified booleans and integers into native types. Strips
  `ArtifactMetadata` outside `.gemini/antigravity-cli/brain/` (forcing
  `UserFacing: false`) and defaults `Overwrite: true` on non-artifact
  `write_to_file` calls when omitted.

## Sidecar Management (`proxy/sidecar-manager.js`)
- **Supervisor Engine:** Because headless hub mode (`agy --hub`) disables the
  native Go `SidecarManager` in the Language Server, it provides a custom
  supervisor with an authenticated `/sidecars` REST API and UI for background
  workers and 5-field cron tasks. Coordinates restart policies, unified env
  injection (`buildSidecarEnv`), upstream Language Server polling
  (`waitForUpstream()`), and live CSRF token discovery at
  `127.0.0.1:${AGY_HUB_PORT}`.
- **Sidecar Types:**
  - *Standalone:* Defined in `~/.gemini/config/sidecars/<id>/sidecar.json`,
    toggled via `sidecars[id].enabled` in `~/.gemini/config/config.json`.
  - *Plugin:* Defined in `<plugin>/sidecars/<name>/sidecar.json`, namespaced as
    `<plugin-name>/<sidecar-name>`, executed with isolated `cwd`, prepended
    `PATH`, `PLUGIN` UI badge, and isolated config resets.

## Testing & Quality
- **Test Suite & State Isolation:** Bun test runner (`npm test` /
  `bun test ./tests/test-*.js`); never use `node --test` since the gateway runs
  on Bun. Covers custom UI injection and `proxy/custom.css` in
  `tests/test-custom-ui.js`, and maintains state isolation by cleaning up mock
  environment variables and filesystem fixtures in `finally` blocks (e.g.,
  `tests/test-sidecar-manager.js`, `tests/test-security.js`) to prevent CSRF
  token or auth state leakage between test suites.
