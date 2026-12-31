<!-- dark-draft: storytold/photocraft -->
<!-- draft-state: ready -->
# Upstream issue draft: storytold/photocraft

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/storytold/photocraft/issues/new
- **Stars:** 87037 · **Generated:** 2026-12-31T06:43:31.490Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("Perf (nightly)", "FreeBSD", "SonarCloud")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Perf (nightly) (`.github/workflows/perf-nightly.yml`)

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/52894286285 — dark (conclusion: `cancelled`), 2026-12-31 03:30 UTC
- Dark since: 2026-12-05 03:29 UTC (first run of the current streak)
- Job / step: `perf (macOS, Apple GPU)` → `Run benchmarks`
- Likely cause: The job has exceeded the maximum execution time of 2h0m0s

<details><summary>End of the job log</summary>

```
   Compiling craft-haptics v0.1.0 (https://github.com/storytold/craft-libs?rev=85407fa6e7196f6c7801171c27ee1480f381585f#85407fa6)
   Compiling photocraft-testkit v0.26.0 (/Users/runner/work/photocraft/photocraft/crates/testkit)
   Compiling egui_kittest v0.37.0 (https://github.com/storytold/egui.git?rev=3825167ffcd80f99c1c72993f084d7cd86c50ba9#3825167f)
   Compiling photocraft-engine-paint v0.26.0 (/Users/runner/work/photocraft/photocraft/crates/engine-paint)
   Compiling photocraft-engine-vector v0.26.0 (/Users/runner/work/photocraft/photocraft/crates/engine-vector)
   Compiling photocraft-engine v0.26.0 (/Users/runner/work/photocraft/photocraft/crates/engine)
   Compiling wat v1.263.0
##[error]The operation was canceled.
```

</details>

### FreeBSD (`.github/workflows/freebsd.yml`)

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/52886234846 — dark (conclusion: `failure`), 2026-12-31 02:26 UTC
- Dark since: 2026-12-24 02:25 UTC (first run of the current streak)
- Job / step: `freebsd / FreeBSD 15 x86_64 (build + test)` → `Build and test`
- Likely cause: The action has timed out.

<details><summary>End of the job log</summary>

```
   Compiling craft-nightly v0.1.0 (https://github.com/storytold/craft-libs?rev=85407fa6e7196f6c7801171c27ee1480f381585f#85407fa6)
   Compiling photocraft-web v0.26.0 (/home/runner/work/photocraft/photocraft/apps/photocraft-web)
   Compiling photocraft-oil-round-proof v0.26.0 (/home/runner/work/photocraft/photocraft/crates/oil-round-proof)
error: could not compile `photocraft-ui-egui` (lib test)
Caused by:
  process didn't exit successfully: `/root/.rustup/toolchains/1.100.0-x86_64-unknown-freebsd/bin/rustc --crate-name photocraft_ui_egui --edition=2024 crates/ui-egui/src/lib.rs --error-format=json --json=diagnostic-rende…
warning: build failed, waiting for other jobs to finish...
##[error]Process completed with exit code 101.
```

</details>

### SonarCloud (`.github/workflows/sonarcloud.yml`)

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/52805486513 — dark (conclusion: `failure`), 2026-12-30 17:44 UTC
- Dark since: 2026-12-30 17:44 UTC (first run of the current streak)
- Job / step: `sonarcloud / SonarCloud Scan` → `Fail on Rust shard test failures`
- Likely cause: Coverage shard 3 tests failed (exit 100)

<details><summary>End of the job log</summary>

```
19:21:15.743 INFO  ------------- Upload SCA dependency files
19:21:17.302 INFO  Successfully sent architecture data
19:21:19.232 INFO  Sensor cache published successfully
19:21:26.514 INFO  Analysis total time: 14:29.897 min
19:21:26.516 INFO  SonarScanner Engine completed successfully
19:21:26.729 INFO  EXECUTION SUCCESS
19:21:26.730 INFO  Total time: 14:34.663s
##[error]Coverage shard 3 tests failed (exit 100)
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining photocraft!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
