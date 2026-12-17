---
topic: antigravity-container-setup
category: knowledge
tags: [knowledge, antigravity-container-setup]
updated_at: 2026-12-17T07:01:21.242113+00:00
confidence: 0.95
---

# Knowledge: Antigravity-Container-Setup

- Interactive Antigravity CLI container authentication can be executed via:
docker run -it --rm -v '<host-path>:/home/developer/.gemini'
jklinker/antigravity-docker:latest setup

- Minimal container environments may lack `/usr/share/fonts/` and fontconfig
configuration, causing SVG `<text>` elements processed by librsvg to render as
tofu glyphs unless TrueType fonts are bundled directly.

- Without sudo access in the container, standalone static binaries such as
FFmpeg can be installed into /home/developer/.local/bin, which is already
present on PATH.

- Antigravity accesses the host Docker daemon and Komodo stacks and host volumes
without mounting `/var/run/docker.sock` by leveraging host environment variables
(`HOST_SSH_HOST`, `HOST_SSH_USER`, `HOST_SSH_PORT`) and an authorized SSH key
bind-mounted at `/home/developer/.ssh` from `/mnt/user/docker/antigravity/ssh`.

- Because `agy` is installed dynamically during `docker build` via
`https://antigravity.google/cli/install.sh`, the shipped CLI version can be
extracted post-build using `docker run --rm --entrypoint agy <image> --version |
tr -d '[:space:]'` to tag release images (`<AGY_VERSION>` and
`<AGY_VERSION>-slim`).

- `antigravity-docker/entrypoint.sh` runs under `set -e` and executes
`chown -R developer:developer /home/developer` on startup; mounting any volume
or directory under `/home/developer` as read-only (`:ro`) causes `chown -R` to
fail with `Read-only file system` and crash-loops the container before
`auth-proxy.js` or `agy` start.

- The `antigravity` container on `unraid-nas` bind-mounts `/tmp` to the Unraid
`build` share so large temporary build and media-rendering files do not consume
space inside `docker.img`.

- Bind-mounting /home/developer/.android to persistent host storage preserves
the generated adbkey keypair across container rebuilds, preventing repeated ADB
unauthorized prompts on Android devices.

- Passing `/dev/dri/renderD128` into `jklinker/antigravity:slim` alone does not
enable Intel iGPU acceleration for headless Chromium because `/dev/dri` only
exposes the kernel DRM interface; userspace Mesa/Vulkan drivers
(`libvulkan_intel.so`, `iris_dri.so`, `libEGL_mesa`) are also required inside
the container.

- entrypoint.sh runs the image-baked /usr/local/bin/auth-proxy.js by default;
set DEV_MODE=true or AGY_DEV_PROXY=true to load
/workspace/antigravity-docker/proxy/auth-proxy.js directly on restart without
rebuilding the image.

- In antigravity-docker translation-proxy.js, custom models must be injected in
injectAvailableModels() before resolving tieredModelIds so agent tiers can route
to custom OpenAI/local models via models-manager placeholders (e.g.,
MODEL_PLACEHOLDER_M561).
