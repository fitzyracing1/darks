<!-- dark-draft: storytold/photocraft -->
<!-- draft-state: ready -->
# Upstream issue draft: storytold/photocraft

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/storytold/photocraft/issues/new
- **Stars:** 83021 · **Generated:** 2026-12-05T06:43:45.518Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("CI", "FreeBSD", "Perf (nightly)")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/47487081105 — dark (conclusion: `cancelled`), 2026-12-05 06:05 UTC
- Dark since: 2026-12-04 08:22 UTC (first run of the current streak)
- Job / step: `turn / main CI turn` → `Wait for the turn`
- Likely cause: Canceling since a higher priority waiting request for main-ci-jobs-turn-CI-refs/heads/main- exists

<details><summary>End of the job log</summary>

```
✅ Checksum verification passed. checksum=9db01a8e795ffa77e0220de75c37f3fde83ec8e411e1fad8932977a13d49e8d0
[command]/usr/bin/tar xz --warning=no-unknown-keyword --overwrite -C /home/runner/work/_temp/e0078550-e2a8-494f-b3f7-5ba56d2d45ac -f /home/runner/work/_temp/1c21c00d-c8cc-40e1-ade1-18e10157d6b2
Initialized
[harden-runner] main-step
View security insights and recommended policy at:
https://app.stepsecurity.io/github/storytold/photocraft/actions/runs/47487081105
##[start-action display=Wait for the turn;id=turn.turn]
##[error]The operation was canceled.
```

</details>

### FreeBSD (`.github/workflows/freebsd.yml`)

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/47467522632 — dark (conclusion: `failure`), 2026-12-05 02:26 UTC
- Dark since: 2026-12-05 02:26 UTC (first run of the current streak)
- Job / step: `freebsd / FreeBSD 15 x86_64 (build + test)` → `Build and test`
- Likely cause: The action has timed out.

<details><summary>End of the job log</summary>

```
test psd_export::tests::alpha_names_count_the_merged_transparency ... ok
test psd_export::tests::an_opaque_save_drops_a_kept_merged_transparency_marker ... ok
test psd_export::tests::a_file_over_the_limit_after_compression_is_psb ... ok
test psd_export::tests::banded_layers_round_trip ... ok
error: test failed, to rerun pass `-p photocraft-io --lib`
Caused by:
  process didn't exit successfully: `/var/tmp/craft-target/debug/build/photocraft-io/c315f11138c22764/out/photocraft_io-c315f11138c22764` (signal: 11, SIGSEGV: invalid memory reference)
##[error]Process completed with exit code 101.
```

</details>

### Perf (nightly) (`.github/workflows/perf-nightly.yml`)

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/47473510259 — dark (conclusion: `cancelled`), 2026-12-05 03:29 UTC
- Dark since: 2026-12-05 03:29 UTC (first run of the current streak)
- Job / step: `perf (macOS, Apple GPU)` → `Run benchmarks`
- Likely cause: The job has exceeded the maximum execution time of 2h0m0s

<details><summary>End of the job log</summary>

```
   Compiling photocraft-engine v0.23.1 (/Users/runner/work/photocraft/photocraft/crates/engine)
   Compiling photocraft-gpu v0.23.1 (/Users/runner/work/photocraft/photocraft/crates/gpu)
   Compiling kittest v0.5.0
   Compiling memory-stats v1.2.0
   Compiling open v5.4.5
   Compiling egui_kittest v0.37.0 (https://github.com/storytold/egui.git?rev=399fc6e0ea65059e37de680f11ebbd177bf7d4ff#399fc6e0)
   Compiling photocraft-testkit v0.23.1 (/Users/runner/work/photocraft/photocraft/crates/testkit)
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining photocraft!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
