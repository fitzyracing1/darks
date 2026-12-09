<!-- dark-draft: storytold/photocraft -->
<!-- draft-state: ready -->
# Upstream issue draft: storytold/photocraft

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/storytold/photocraft/issues/new
- **Stars:** 83719 · **Generated:** 2026-12-09T00:54:53.033Z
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

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/47970932381 — dark (conclusion: `failure`), 2026-12-08 02:27 UTC
- Dark since: 2026-12-05 02:26 UTC (first run of the current streak)
- Job / step: `freebsd / FreeBSD 15 x86_64 (build + test)` → `Build and test`
- Likely cause: The action has timed out.

<details><summary>End of the job log</summary>

```
test menus::view_cmds::arrange::arrange_match_location_clamp_tests::matched_location_preserves_the_fitting_screen_axis_when_rotated ... ok
test menus::view_cmds::arrange::arrange_match_location_clamp_tests::match_location_and_all_keep_a_fully_visible_small_image_off_center has been running for over 60 seconds
test menus::view_cmds::arrange::arrange_match_location_clamp_tests::match_location_and_all_stop_at_both_large_image_edges_on_a_hidden_tab has been running for over 60 seconds
test menus::view_cmds::arrange::arrange_match_location_clamp_tests::match_location_clamps_only_the_overflowing_axis_of_a_fully_visible_strip has been running for over 60 seconds
error: test failed, to rerun pass `-p photocraft-ui-egui --lib`
Caused by:
  process didn't exit successfully: `/var/tmp/craft-target/debug/build/photocraft-ui-egui/c07cf4bced14a2da/out/photocraft_ui_egui-c07cf4bced14a2da` (signal: 9, SIGKILL: kill)
##[error]Process completed with exit code 101.
```

</details>

### Perf (nightly) (`.github/workflows/perf-nightly.yml`)

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/47979239590 — dark (conclusion: `cancelled`), 2026-12-08 03:29 UTC
- Dark since: 2026-12-05 03:29 UTC (first run of the current streak)
- Job / step: `perf (macOS, Apple GPU)` → `Run benchmarks`
- Likely cause: The job has exceeded the maximum execution time of 2h0m0s

<details><summary>End of the job log</summary>

```
   Compiling open v5.4.5
   Compiling memory-stats v1.2.0
   Compiling photocraft-testkit v0.24.3 (/Users/runner/work/photocraft/photocraft/crates/testkit)
   Compiling egui_kittest v0.37.0 (https://github.com/storytold/egui.git?rev=6efc317490d9aaac118cd7a2bc9471b0a2eca96d#6efc3174)
   Compiling photocraft-engine-paint v0.24.3 (/Users/runner/work/photocraft/photocraft/crates/engine-paint)
   Compiling photocraft-engine-vector v0.24.3 (/Users/runner/work/photocraft/photocraft/crates/engine-vector)
   Compiling photocraft-engine v0.24.3 (/Users/runner/work/photocraft/photocraft/crates/engine)
##[error]The operation was canceled.
```

</details>

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/48194982032 — dark (conclusion: `cancelled`), 2026-12-09 00:19 UTC
- Dark since: 2026-12-08 17:56 UTC (first run of the current streak)
- Job / step: `turn / main CI turn` → `Wait for the turn`
- Likely cause: Canceling since a higher priority waiting request for main-ci-jobs-turn-CI-refs/heads/main- exists

<details><summary>End of the job log</summary>

```
✅ Checksum verification passed. checksum=9db01a8e795ffa77e0220de75c37f3fde83ec8e411e1fad8932977a13d49e8d0
[command]/usr/bin/tar xz --warning=no-unknown-keyword --overwrite -C /home/runner/work/_temp/30052876-9a99-4bee-b2a1-8b5619ea0ffa -f /home/runner/work/_temp/8114e378-2212-4678-91d2-87545ac45643
Initialized
[harden-runner] main-step
View security insights and recommended policy at:
https://app.stepsecurity.io/github/storytold/photocraft/actions/runs/48194982032
##[start-action display=Wait for the turn;id=turn.turn]
##[error]The operation was canceled.
```

</details>

### SonarCloud (`.github/workflows/sonarcloud.yml`)

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/48187294920 — dark (conclusion: `failure`), 2026-12-08 23:30 UTC
- Dark since: 2026-12-08 23:30 UTC (first run of the current streak)
- Job / step: `sonarcloud / SonarCloud Scan` → `Fail on Rust shard test failures`
- Likely cause: Coverage shard 2 tests failed (exit 100)

<details><summary>End of the job log</summary>

```
00:42:28.923 INFO  ------------- Upload SCA dependency files
00:42:30.438 INFO  Successfully sent architecture data
00:42:32.350 INFO  Sensor cache published successfully
00:42:35.002 INFO  Analysis total time: 3:46.789 min
00:42:35.005 INFO  SonarScanner Engine completed successfully
00:42:35.156 INFO  EXECUTION SUCCESS
00:42:35.157 INFO  Total time: 3:52.279s
##[error]Coverage shard 2 tests failed (exit 100)
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining photocraft!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
