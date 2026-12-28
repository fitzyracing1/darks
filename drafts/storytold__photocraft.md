<!-- dark-draft: storytold/photocraft -->
<!-- draft-state: ready -->
# Upstream issue draft: storytold/photocraft

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/storytold/photocraft/issues/new
- **Stars:** 86329 · **Generated:** 2026-12-28T00:53:19.638Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Skipped: upstream already tracking

- Docker web image (`.github/workflows/docker-web.yml`): [issue #26418](https://github.com/storytold/photocraft/issues/26418) "docker-web.yml fails on the bot's grouped action-update PRs, which get no repository secrets"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: 4 workflows dark on main ("Perf (nightly)", "FreeBSD", "PhotoCraft unsigned nightly", +1 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Perf (nightly) (`.github/workflows/perf-nightly.yml`)

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/52050844091 — dark (conclusion: `cancelled`), 2026-12-27 03:29 UTC
- Dark since: 2026-12-05 03:29 UTC (first run of the current streak)
- Job / step: `perf (macOS, Apple GPU)` → `Run benchmarks`
- Likely cause: The job has exceeded the maximum execution time of 2h0m0s

<details><summary>End of the job log</summary>

```
   Compiling craft-haptics v0.1.0 (https://github.com/storytold/craft-libs?rev=bcdf58ee96581c293c18e0da728cfcbaa2a36072#bcdf58ee)
   Compiling photocraft-testkit v0.24.6 (/Users/runner/work/photocraft/photocraft/crates/testkit)
   Compiling photocraft-engine-paint v0.24.6 (/Users/runner/work/photocraft/photocraft/crates/engine-paint)
   Compiling photocraft-engine-vector v0.24.6 (/Users/runner/work/photocraft/photocraft/crates/engine-vector)
   Compiling photocraft-engine v0.24.6 (/Users/runner/work/photocraft/photocraft/crates/engine)
   Compiling egui_kittest v0.37.0 (https://github.com/storytold/egui.git?rev=3825167ffcd80f99c1c72993f084d7cd86c50ba9#3825167f)
   Compiling wat v1.263.0
##[error]The operation was canceled.
```

</details>

### FreeBSD (`.github/workflows/freebsd.yml`)

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/52044170715 — dark (conclusion: `failure`), 2026-12-27 02:25 UTC
- Dark since: 2026-12-24 02:25 UTC (first run of the current streak)
- Job / step: `freebsd / FreeBSD 15 x86_64 (build + test)` → `Build and test`
- Likely cause: The action has timed out.

<details><summary>End of the job log</summary>

```
   Compiling cap v0.1.2
   Compiling photocraft-web v0.24.6 (/home/runner/work/photocraft/photocraft/apps/photocraft-web)
   Compiling photocraft-oil-round-proof v0.24.6 (/home/runner/work/photocraft/photocraft/crates/oil-round-proof)
error: could not compile `photocraft-ui-egui` (lib test)
Caused by:
  process didn't exit successfully: `/root/.rustup/toolchains/1.100.0-x86_64-unknown-freebsd/bin/rustc --crate-name photocraft_ui_egui --edition=2024 crates/ui-egui/src/lib.rs --error-format=json --json=diagnostic-rende…
warning: build failed, waiting for other jobs to finish...
##[error]Process completed with exit code 101.
```

</details>

### PhotoCraft unsigned nightly (`.github/workflows/nightly.yml`)

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/52060144700 — dark (conclusion: `failure`), 2026-12-27 05:01 UTC
- Dark since: 2026-12-26 05:02 UTC (first run of the current streak)
- Job / step: `unsigned / WebAssembly nightly ZIP`
- Likely cause: The hosted runner lost communication with the server. Anything in your workflow that terminates the runner process, starves it for CPU/Memory, or blocks its network access can cause this error.

### SonarCloud (`.github/workflows/sonarcloud.yml`)

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/52185103799 — dark (conclusion: `failure`), 2026-12-27 23:01 UTC
- Dark since: 2026-12-27 23:01 UTC (first run of the current streak)
- Job / step: `sonarcloud / SonarCloud Scan` → `SonarCloud Scan`
- Likely cause: Action failed: The process '/opt/hostedtoolcache/sonar-scanner-cli/8.1.0-build.6389/linux-x64/bin/sonar-scanner' failed with exit code 3

<details><summary>End of the job log</summary>

```
	at java.net.http/jdk.internal.net.http.HttpClientFacade.send(Unknown Source)
	at org.sonar.scanner.http.transport.JdkHttpClient.send(JdkHttpClient.java:242)
	at org.sonar.scanner.http.transport.JdkHttpClient.followRedirects(JdkHttpClient.java:176)
	at org.sonar.scanner.http.transport.JdkHttpClient.execute(JdkHttpClient.java:148)
	... 19 common frames omitted
00:42:49.384 INFO  EXECUTION FAILURE
00:42:49.385 INFO  Total time: 13:13.431s
##[error]Action failed: The process '/opt/hostedtoolcache/sonar-scanner-cli/8.1.0-build.6389/linux-x64/bin/sonar-scanner' failed with exit code 3
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining photocraft!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
