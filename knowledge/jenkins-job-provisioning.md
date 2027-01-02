---
topic: jenkins-job-provisioning
category: knowledge
tags: [knowledge, jenkins-job-provisioning]
updated_at: 2027-01-02T07:01:14.567064+00:00
compacted_at: 2026-12-26T07:36:22.191273+00:00
compacted_bullets: 13
compacted_chars: 3052
confidence: 0.95
---

# Knowledge: Jenkins Job Provisioning

## Storage, Ownership, and Reloading

- Jenkins on `unraid-nas` (`192.168.1.95`, `jenkins.klinker.computer`) mounts
  `/mnt/user/docker/jenkins/home` at `/var/jenkins_home` as `jenkins:jenkins`
  (`1000:1000`, matching host `jklinker:1000`).
- Job configs live at `<JENKINS_HOME>/jobs/<job-name>/config.xml` with
  `1000:1000` ownership and `0644` permissions.
- `java.nio.file.AccessDeniedException` during archiving or fingerprinting
  (e.g., `/var/jenkins_home/fingerprints/<prefix>`) indicates `root:root`
  ownership on host subdirectories; fix with `chown -R 1000:1000`.
- After editing `config.xml` on disk, validate it with `xmllint --noout` and
  Python `ElementTree`, then reload or restart the `jenkins` container via
  Komodo (`komodo_restart_container`) to apply changes and clear in-memory
  `OldDataMonitor` warnings. Confirm JNLP agents (`unraid-server-docker-agent`,
  `unraid-server-android-agent`) reconnect.

## `config.xml` Schema and Credentials

- Use `<scm class="hudson.plugins.git.GitSCM" ...>` (not `hudson.scm.GitSCM`).
  An unresolved class silently falls back to `NullSCM`
  (`hudson.scm.NullChangeLogParser` in `build.xml`), skipping checkout and
  running steps in an empty workspace.
- In JUnit plugin >= `1465.v025001ca_dc18`,
  `hudson.tasks.junit.JUnitResultArchiver` replaced `<keepLongStdio>` with
  `<stdioRetention>` (`NONE`, `FAILED`, `ALL`; `false` maps to `NONE`).
  Retaining `<keepLongStdio>` triggers an `OldDataMonitor`
  `CannotResolveClassException`.
- Binding nonexistent credential IDs fails builds before build steps run. Omit
  bindings until credentials exist in Jenkins and guard optional deploy steps
  in shell scripts (`if [ -n "${SECRET_VAR:-}" ]`).
- XML-escape quotes for semicolon-separated build args in `config.xml`, e.g.,
  `--build-arg &quot;BASALT_MODELS=qwen4exp;museglimmer;mistral5&quot;`.

## Job Patterns and Build Hygiene

- The `basalt` freestyle job (`jobs/basalt/config.xml`) runs on the `docker`
  agent with a weekly timer (`H H * * 0`), `LogRotator` keeping 10 builds,
  `SlackNotifier` on failure, and a `dockerhub` credential binding. Triggering
  initial builds requires web UI auth (`403` on unauthenticated GET).
- On persistent Android workspaces using `./gradlew --no-daemon`, clear stale
  `app/build/outputs/apk/release` files before `assembleRelease` so wildcard
  `*.apk` archiving avoids leftover APKs.
- Set `LogRotator` `artifactNumToKeep` to cap retained artifacts independently
  of build log history.

## Troubleshooting Git Fetch Failures

- For `curl 7` (`Recv failure` / `Connection reset by peer`) or port 443
  connect failures, compare across hosts (`unraid-nas`, `antigravity-docker`)
  and GitHub edge IPs (`140.82.112.0/22`) against controls (`www.google.com`,
  `www.githubstatus.com`).
- Consistent failures at the same RTT (e.g., 43 ms) indicate an upstream
  ISP/router or regional GitHub edge drop rather than a Jenkins or container
  fault, even when `githubstatus.com` reports all systems operational.

- Unraid Jenkins job configs and build logs are stored at
/mnt/user/docker/jenkins/home/jobs/<job>/config.xml and builds/<n>/log;
klinker41 jobs run on unraid-server-docker-agent (assignedNode: docker) using
credential klinker41, branch */main, and SCMTrigger (H/15 * * * *).
- SCMTrigger polling automatically schedules build #1 when no existing build is
found, failing immediately on git fetch if the GitHub repository has not yet
been created or pushed.
