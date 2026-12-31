---
topic: android-builds-in-antigravity
category: knowledge
tags: [android, gradle, antigravity-docker, toolchain]
updated_at: 2026-12-31T07:32:58.440545+00:00
compacted_at: 2026-12-31T07:32:58.440545+00:00
compacted_bullets: 14
compacted_chars: 3087
confidence: 1.0
---

# Android Builds in Antigravity

## Toolchain & Environment

- Persistent Android toolchain on the `~/.gemini` NVMe volume at
  `/home/developer/.gemini/android-toolchain/` survives container restarts and
  rebuilds without `sudo` or Dockerfile edits:
  - Temurin JDK 21 and 17 (registered via
    `org.gradle.java.installations.paths`).
  - Android SDK at `/home/developer/.gemini/android-toolchain/sdk` with
    `cmdline-tools` (`android` CLI), `platform-tools`, `build-tools`
    36.0.0/37.0.0, and platforms `android-36`/`android-37.2`.
- Wrappers in `/home/developer/.gemini/antigravity-cli/bin/` (on `PATH` in
  `antigravity-docker`) for `java`, `javac`, `android`, `sdkmanager`, `adb`,
  `aapt2`, etc. auto-export `JAVA_HOME`, `ANDROID_HOME`, `ANDROID_SDK_ROOT`,
  and default `GRADLE_USER_HOME=/home/developer/.gemini/gradle`.

## Gradle Home & Container Isolation

- Explicitly set `GRADLE_USER_HOME=/home/developer/.gradle` in the container
  env to use a `/home/developer/.gradle` bind mount instead of the `java`
  wrapper's default (`/home/developer/.gemini/gradle`).
- Never share a `GRADLE_USER_HOME` (`~/.gradle`) bind mount across containers
  (e.g., `antigravity` and `jenkins-android-agent`): daemon registries, PID
  files, and lock-managed caches assume a single namespace. Isolate each
  container's `~/.gradle` on the host, or run an HTTP
  `gradle/build-cache-node` to share task outputs.

## Gradle Configuration & Resource Tuning

- `/home/developer/.gemini/gradle/gradle.properties` enables build caching
  (`org.gradle.caching=true`), parallel execution, and JDK 17/21 discovery
  (`org.gradle.java.installations.paths`). Custom JVM heap/metaspace and
  worker caps (`org.gradle.jvmargs`, `kotlin.daemon.jvmargs`,
  `org.gradle.workers.max`) were removed after lifting the 8 GiB limit on
  `antigravity`.
- `$GRADLE_USER_HOME/gradle.properties` overrides repo `gradle.properties`,
  letting repos keep high server limits (`-Xmx12g`,
  `kotlin.daemon.jvm.options=-Xmx6g`) while capping constrained hosts:
  - 4-vCPU / 16 GB GitHub Actions runners: `-Xmx4096m`, `-Xmx2g`,
    `org.gradle.workers.max=4`.
  - 8 GiB cgroup container reporting 20 host threads (prevents OOM kills such
    as during `ktfmtFormat`): `org.gradle.jvmargs=-Xmx2560m`,
    `kotlin.daemon.jvmargs=-Xmx2048m`, `org.gradle.workers.max=4`.
  - 20-thread hybrid CPU (8 P-cores + 12 E-cores): `org.gradle.workers.max=10`
    halves peak load average on single-module Android builds without slowing
    wall-clock time.

## Concurrency & Daemon RAM Safety

- Always pass `--no-daemon` inside `antigravity`; otherwise idle Gradle
  (`-Xmx12g`) and Kotlin (`-Xmx6g`) daemons remain pinned in RAM (~12.8 GB in
  `jellyfin-client`).
- Avoid concurrent Gradle builds in the container (causes Kotlin compiler
  `OutOfMemoryError`); wait for active builds to finish and pass
  `--no-parallel` when memory is tight.
- Pushing to `jellyfin-client` also triggers a concurrent Jenkins build on
  `unraid-server-android-agent` (~11 GB spike); overlapping daemons and
  Jenkins builds can exhaust host RAM.
