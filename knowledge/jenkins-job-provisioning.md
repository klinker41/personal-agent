---
topic: jenkins-job-provisioning
category: knowledge
tags: [knowledge, jenkins-job-provisioning]
updated_at: 2026-12-21T07:02:11.014290+00:00
compacted_at: 2026-12-19T07:33:47.838697+00:00
compacted_bullets: 11
compacted_chars: 2611
confidence: 0.95
---

# Knowledge: Jenkins Job Provisioning

## Storage, Ownership, and Reloading

- Jenkins on `unraid-nas` (`192.168.1.95`, `jenkins.klinker.computer`) mounts
  `/mnt/user/docker/jenkins/home` at `/var/jenkins_home` and runs as
  `jenkins:jenkins` (`1000:1000`, matching host `jklinker:1000`).
- Job configs live at `<JENKINS_HOME>/jobs/<job-name>/config.xml`; keep files
  at `1000:1000` ownership and `0644` permissions.
- `java.nio.file.AccessDeniedException` during archiving or fingerprinting
  (e.g., `/var/jenkins_home/fingerprints/<prefix>`) indicates `root:root`
  ownership on host subdirectories; fix with `chown -R 1000:1000`.
- After creating or editing `config.xml` on disk, reload config or restart the
  `jenkins` container via Komodo (`komodo_restart_container`) to apply changes
  and clear in-memory `OldDataMonitor` warnings. Confirm JNLP agents
  (`unraid-server-docker-agent`, `unraid-server-android-agent`) reconnect.

## `config.xml` Schema and Credentials

- Use `<scm class="hudson.plugins.git.GitSCM" ...>` (not `hudson.scm.GitSCM`).
  An unresolved SCM class silently falls back to `NullSCM`
  (`hudson.scm.NullChangeLogParser` in `build.xml`), skipping checkout and
  running build steps in an empty workspace.
- In JUnit plugin >= `1465.v025001ca_dc18`,
  `hudson.tasks.junit.JUnitResultArchiver` replaced `<keepLongStdio>` with
  `<stdioRetention>` (`NONE`, `FAILED`, `ALL`; `false` maps to `NONE`).
  Retaining `<keepLongStdio>` triggers an `OldDataMonitor`
  `CannotResolveClassException` warning.
- Binding nonexistent credential IDs fails builds before build steps run. Omit
  bindings until credentials exist in Jenkins and guard optional deploy steps
  in shell scripts (`if [ -n "${SECRET_VAR:-}" ]`).

## Android Gradle Builds

- On persistent agent workspaces using `./gradlew --no-daemon`, clear stale
  `app/build/outputs/apk/release` files before `assembleRelease` so wildcard
  `*.apk` archiving avoids capturing leftover APKs.
- Set `LogRotator` `artifactNumToKeep` to cap retained artifacts independently
  of build log history.

## Troubleshooting Git Fetch Failures

- For `curl 7` (`Recv failure` / `Connection reset by peer`) or port 443
  connect failures, compare across multiple hosts (e.g., `unraid-nas`,
  `antigravity-docker`) and GitHub edge IPs (`140.82.112.0/22`) against
  control endpoints (`www.google.com`, `www.githubstatus.com`).
- Consistent failures at the same RTT (e.g., 43 ms) point to an upstream
  ISP/router or regional GitHub edge drop rather than a Jenkins or container
  fault, even when `githubstatus.com` reports all systems operational.

- The `basalt` freestyle job at
`/mnt/user/docker/jenkins/home/jobs/basalt/config.xml` runs on the `docker`
agent with a weekly rebuild timer (`H H * * 0`), `LogRotator` keeping 10 builds,
`SlackNotifier` on failure, and `dockerhub` credentials binding; Jenkins
requires web UI auth to trigger initial builds (`403` on unauthenticated GET).
