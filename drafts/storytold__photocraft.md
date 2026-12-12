<!-- dark-draft: storytold/photocraft -->
<!-- draft-state: ready -->
# Upstream issue draft: storytold/photocraft

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/storytold/photocraft/issues/new
- **Stars:** 84192 · **Generated:** 2026-12-12T06:49:45.236Z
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

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/48919656422 — dark (conclusion: `failure`), 2026-12-12 02:31 UTC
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
test result: FAILED. 8465 passed; 1 failed; 5 ignored; 0 measured; 0 filtered out; finished in 1378.64s
error: test failed, to rerun pass `-p photocraft-ui-egui --lib`
##[error]Process completed with exit code 101.
```

</details>

### Perf (nightly) (`.github/workflows/perf-nightly.yml`)

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/48925821636 — dark (conclusion: `cancelled`), 2026-12-12 03:33 UTC
- Dark since: 2026-12-05 03:29 UTC (first run of the current streak)
- Job / step: `perf (macOS, Apple GPU)` → `Run benchmarks`
- Likely cause: The job has exceeded the maximum execution time of 2h0m0s

<details><summary>End of the job log</summary>

```
   Compiling memory-stats v1.2.0
   Compiling open v5.4.5
   Compiling egui_kittest v0.37.0 (https://github.com/storytold/egui.git?rev=c4550042e06a4bb43b2c453464b21e247e295dff#c4550042)
   Compiling photocraft-engine-vector v0.24.6 (/Users/runner/work/photocraft/photocraft/crates/engine-vector)
   Compiling photocraft-engine-paint v0.24.6 (/Users/runner/work/photocraft/photocraft/crates/engine-paint)
   Compiling photocraft-engine v0.24.6 (/Users/runner/work/photocraft/photocraft/crates/engine)
   Compiling photocraft-testkit v0.24.6 (/Users/runner/work/photocraft/photocraft/crates/testkit)
##[error]The operation was canceled.
```

</details>

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/48942212511 — dark (conclusion: `cancelled`), 2026-12-12 06:33 UTC
- Dark since: 2026-12-11 17:23 UTC (first run of the current streak)
- Job / step: `turn / main CI turn` → `Wait for the turn`
- Likely cause: Canceling since a higher priority waiting request for main-ci-jobs-turn-CI-refs/heads/main- exists

<details><summary>End of the job log</summary>

```
✅ Checksum verification passed. checksum=9db01a8e795ffa77e0220de75c37f3fde83ec8e411e1fad8932977a13d49e8d0
[command]/usr/bin/tar xz --warning=no-unknown-keyword --overwrite -C /home/runner/work/_temp/6225f0de-d2d8-4430-9740-a5c245faa599 -f /home/runner/work/_temp/2f4691db-b50f-4c4f-9ebf-8936bf086a8b
Initialized
[harden-runner] main-step
View security insights and recommended policy at:
https://app.stepsecurity.io/github/storytold/photocraft/actions/runs/48942212511
##[start-action display=Wait for the turn;id=turn.turn]
##[error]The operation was canceled.
```

</details>

### Release (`.github/workflows/release.yml`)

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/48920379039 — dark (conclusion: `failure`), 2026-12-12 02:38 UTC
- Dark since: 2026-12-12 02:38 UTC (first run of the current streak)
- Job / step: `release / Linux riscv64` → `Run storytold/craft-common-actions/actions/install-riscv64-cross@main`
- Likely cause: E: Unable to correct problems, you have held broken packages.

<details><summary>End of the job log</summary>

```
                    Depends: libstdc++6:riscv64 (>= 13.1) but it is not going to be installed
 libllvm20:riscv64 : Depends: libatomic1:riscv64 (>= 4.8) but it is not going to be installed
                     Depends: libgcc-s1:riscv64 (>= 4.2) but it is not going to be installed
                     Depends: libstdc++6:riscv64 (>= 12) but it is not going to be installed
 mesa-libgallium:riscv64 : Depends: libgcc-s1:riscv64 (>= 4.3) but it is not going to be installed
                           Depends: libstdc++6:riscv64 (>= 11) but it is not going to be installed
E: Unable to correct problems, you have held broken packages.
##[error]Process completed with exit code 100.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining photocraft!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
