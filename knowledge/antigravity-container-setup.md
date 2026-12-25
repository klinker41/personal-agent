---
topic: antigravity-container-setup
category: knowledge
tags: [knowledge, antigravity-container-setup]
updated_at: 2026-12-25T07:02:26.678362+00:00
compacted_at: 2026-12-21T07:35:15.294016+00:00
compacted_bullets: 16
compacted_chars: 3475
confidence: 0.95
---

# Knowledge: Antigravity-Container-Setup

## Authentication & Persistence

- Run interactive CLI auth with:
  `docker run -it --rm -v '<host-path>:/home/developer/.gemini'`
  `jklinker/antigravity-docker:latest setup`
- In `agy` 1.6.1, `--remote-control` and `--remote-control-name` are removed;
  interactive and remote auth use `agy --hub` Connect-RPC endpoints instead.
- Never mount volumes under `/home/developer` read-only (`:ro`).
  `entrypoint.sh` runs `chown -R developer:developer /home/developer` under
  `set -e`, causing `Read-only file system` crash-loops before `auth-proxy.js`
  or `agy` start.
- Access host Docker, Komodo stacks, and volumes without mounting
  `/var/run/docker.sock` by setting `HOST_SSH_HOST`, `HOST_SSH_USER`, and
  `HOST_SSH_PORT` with an authorized key bind-mounted at
  `/home/developer/.ssh` from `/mnt/user/docker/antigravity/ssh`.
- Bind-mount `/home/developer/.android` persistently to preserve `adbkey`
  across rebuilds and avoid repeated ADB unauthorized prompts.
- On `unraid-nas`, `/tmp` is bind-mounted to the Unraid `build` share so large
  temporary build and media-rendering files do not fill `docker.img`.

## Build, Runtime & Proxy

- `agy` installs dynamically during `docker build` from
  `https://antigravity.google/cli/install.sh`. Extract its version post-build
  via `docker run --rm --entrypoint agy <image> --version | tr -d '[:space:]'`
  to tag `<AGY_VERSION>` and `<AGY_VERSION>-slim`.
- Without `sudo`, install standalone static binaries (e.g., FFmpeg) into
  `/home/developer/.local/bin`, which is already on `PATH`.
- `entrypoint.sh` runs `/usr/local/bin/auth-proxy.js` by default; set
  `DEV_MODE=true` or `AGY_DEV_PROXY=true` to load
  `/workspace/antigravity-docker/proxy/auth-proxy.js` on restart without
  rebuilding.
- In `translation-proxy.js`, inject custom models in `injectAvailableModels()`
  before resolving `tieredModelIds` so agent tiers can route to custom
  OpenAI/local models via placeholders (e.g., `MODEL_PLACEHOLDER_M561`).

## Fonts & GPU Acceleration

- Minimal containers may lack `/usr/share/fonts/` and fontconfig config,
  causing librsvg to render SVG `<text>` as tofu glyphs unless TrueType fonts
  are bundled directly.
- Passing `/dev/dri/renderD128` into `jklinker/antigravity:slim` alone does not
  enable Intel iGPU acceleration for headless Chromium; userspace Mesa/Vulkan
  drivers (`libvulkan_intel.so`, `iris_dri.so`, `libEGL_mesa`) are required.

## Mobile UI & Injected CSS (agy 1.6.0+)

- Upstream handles mobile keyboard resizing via inline app height only while
  open, sets `overscroll-behavior: none` on `html`, `body`, and `#root`, and
  pads `agent-input-box` with the bottom safe area. Avoid custom `!important`
  height or padding overrides.
- Estimating bottom safe-area padding from screen height minus available height
  on Android Chrome can add up to 72px extra because the page already sits
  above the system navigation bar.
- Upstream registers `--sidebar-width` as a non-inheriting CSS custom
  property; injected CSS needing it must read a JS-synced variable
  (`--agy-sidebar-width`).
- On Chrome Android Beta with dynamic toolbars and `viewport-fit=cover`,
  neither `#root > .h-\[100dvh\] { height: 100% !important }` nor
  `#root { position: fixed !important; inset: 0 !important; height: auto`
  `!important }` prevents `#root` from extending behind the bottom toolbar.
  Only `100svh` avoids overlap, leaving empty space when toolbars hide.

- Custom model picker providers in ~/.gemini/config/custom_models.json (0600
permissions) can be updated via ModelsManager.saveProvider to preserve API keys
and verified live with testProvider without restarting auth-proxy.js.
