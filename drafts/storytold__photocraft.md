<!-- dark-draft: storytold/photocraft -->
<!-- draft-state: ready -->
# Upstream issue draft: storytold/photocraft

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/storytold/photocraft/issues/new
- **Stars:** 83847 · **Generated:** 2026-12-09T18:39:51.195Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("FreeBSD", "Perf (nightly)", "CI")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### FreeBSD (`.github/workflows/freebsd.yml`)

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/48213188179 — dark (conclusion: `failure`), 2026-12-09 02:27 UTC
- Dark since: 2026-12-05 02:26 UTC (first run of the current streak)
- Job / step: `freebsd / FreeBSD 15 x86_64 (build + test)` → `Build and test`
- Likely cause: The action has timed out.

<details><summary>End of the job log</summary>

```
assertion `left == right` failed: one corner leaves the menus alone
  left: {"": true, "edit.assignProfile": true, "edit.autoAlignLayers": false, "edit.autoBlendLayers": false, "edit.checkSpelling": true, "edit.clear": true, "edit.colorSettings": true, "edit.contentAwareFill": false, "e…
 right: {"": true, "edit.assignProfile": true, "edit.autoAlignLayers": false, "edit.autoBlendLayers": false, "edit.checkSpelling": true, "edit.clear": true, "edit.colorSettings": true, "edit.contentAwareFill": false, "e…
failures:
    menus::perspective_crop_menu_states_tests::a_complete_quad_gates_file_and_window_actions_until_cleared
test result: FAILED. 7791 passed; 1 failed; 5 ignored; 0 measured; 0 filtered out; finished in 846.79s
error: test failed, to rerun pass `-p photocraft-ui-egui --lib`
##[error]Process completed with exit code 101.
```

</details>

### Perf (nightly) (`.github/workflows/perf-nightly.yml`)

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/48222042589 — dark (conclusion: `cancelled`), 2026-12-09 03:35 UTC
- Dark since: 2026-12-05 03:29 UTC (first run of the current streak)
- Job / step: `perf (macOS, Apple GPU)` → `Run benchmarks`
- Likely cause: The job has exceeded the maximum execution time of 2h0m0s

<details><summary>End of the job log</summary>

```
   Compiling memory-stats v1.2.0
   Compiling open v5.4.5
   Compiling egui_kittest v0.37.0 (https://github.com/storytold/egui.git?rev=c4550042e06a4bb43b2c453464b21e247e295dff#c4550042)
   Compiling photocraft-engine-paint v0.24.4 (/Users/runner/work/photocraft/photocraft/crates/engine-paint)
   Compiling photocraft-engine-vector v0.24.4 (/Users/runner/work/photocraft/photocraft/crates/engine-vector)
   Compiling photocraft-engine v0.24.4 (/Users/runner/work/photocraft/photocraft/crates/engine)
   Compiling photocraft-testkit v0.24.4 (/Users/runner/work/photocraft/photocraft/crates/testkit)
##[error]The operation was canceled.
```

</details>

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/48370333717 — dark (conclusion: `cancelled`), 2026-12-09 18:09 UTC
- Dark since: 2026-12-09 17:36 UTC (first run of the current streak)
- Job / step: `turn / main CI turn` → `Wait for the turn`
- Likely cause: Canceling since a higher priority waiting request for main-ci-jobs-turn-CI-refs/heads/main- exists

<details><summary>End of the job log</summary>

```
✅ Checksum verification passed. checksum=9db01a8e795ffa77e0220de75c37f3fde83ec8e411e1fad8932977a13d49e8d0
[command]/usr/bin/tar xz --warning=no-unknown-keyword --overwrite -C /home/runner/work/_temp/ff87087a-15d2-49be-8b91-f13cf2071f35 -f /home/runner/work/_temp/4fc17c3d-908c-4856-badf-e628dabe3128
Initialized
[harden-runner] main-step
View security insights and recommended policy at:
https://app.stepsecurity.io/github/storytold/photocraft/actions/runs/48370333717
##[start-action display=Wait for the turn;id=turn.turn]
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining photocraft!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
