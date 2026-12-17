<!-- dark-draft: storytold/photocraft -->
<!-- draft-state: ready -->
# Upstream issue draft: storytold/photocraft

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/storytold/photocraft/issues/new
- **Stars:** 84804 · **Generated:** 2026-12-17T00:49:18.339Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 4 workflows dark on main ("FreeBSD", "Perf (nightly)", "CI", +1 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### FreeBSD (`.github/workflows/freebsd.yml`)

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/49701167616 — dark (conclusion: `failure`), 2026-12-16 02:24 UTC
- Dark since: 2026-12-05 02:26 UTC (first run of the current streak)
- Job / step: `freebsd / FreeBSD 15 x86_64 (build + test)` → `Build and test`
- Likely cause: The action has timed out.

<details><summary>End of the job log</summary>

```
test scratch_file::tests::alloc_reuses_and_coalesces ... ok
test scratch_file::tests::best_fit_splits_larger_holes ... ok
test scratch_file::tests::cleanup_names_are_strict ... ok
running 1 test
error: test failed, to rerun pass `-p photocraft-raster --lib`
Caused by:
  process didn't exit successfully: `/var/tmp/craft-target/debug/build/photocraft-raster/c246381111bf4153/out/photocraft_raster-c246381111bf4153` (signal: 11, SIGSEGV: invalid memory reference)
##[error]Process completed with exit code 101.
```

</details>

### Perf (nightly) (`.github/workflows/perf-nightly.yml`)

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/49710128337 — dark (conclusion: `cancelled`), 2026-12-16 03:27 UTC
- Dark since: 2026-12-05 03:29 UTC (first run of the current streak)
- Job / step: `perf (macOS, Apple GPU)` → `Run benchmarks`
- Likely cause: The job has exceeded the maximum execution time of 2h0m0s

<details><summary>End of the job log</summary>

```
   Compiling photocraft-gpu v0.24.6 (/Users/runner/work/photocraft/photocraft/crates/gpu)
   Compiling kittest v0.5.0
   Compiling memory-stats v1.2.0
   Compiling open v5.4.5
   Compiling egui_kittest v0.37.0 (https://github.com/storytold/egui.git?rev=dab3e05b3ee4636814834c5d846e12ebcf133dc6#dab3e05b)
   Compiling photocraft-testkit v0.24.6 (/Users/runner/work/photocraft/photocraft/crates/testkit)
   Compiling wat v1.263.0
##[error]The operation was canceled.
```

</details>

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/49938588607 — dark (conclusion: `cancelled`), 2026-12-17 00:09 UTC
- Dark since: 2026-12-16 11:46 UTC (first run of the current streak)
- Job / step: `turn / main CI turn`
- Likely cause: Canceling since a higher priority waiting request for main-ci-jobs-turn-CI-refs/heads/main- exists

### SonarCloud (`.github/workflows/sonarcloud.yml`)

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/49930173784 — dark (conclusion: `failure`), 2026-12-16 23:18 UTC
- Dark since: 2026-12-16 23:01 UTC (first run of the current streak)
- Job / step: `sonarcloud / SonarCloud Scan` → `Fail on Rust shard test failures`
- Likely cause: Coverage shard 4 tests failed (exit 100)

<details><summary>End of the job log</summary>

```
00:32:19.996 INFO  ------------- Upload SCA dependency files
00:32:21.914 INFO  Successfully sent architecture data
00:32:24.256 INFO  Sensor cache published successfully
00:32:25.794 INFO  Analysis total time: 5:35.122 min
00:32:25.796 INFO  SonarScanner Engine completed successfully
00:32:25.916 INFO  EXECUTION SUCCESS
00:32:25.917 INFO  Total time: 5:41.493s
##[error]Coverage shard 2 tests failed (exit 100)
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining photocraft!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
