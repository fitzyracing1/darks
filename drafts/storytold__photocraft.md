<!-- dark-draft: storytold/photocraft -->
<!-- draft-state: ready -->
# Upstream issue draft: storytold/photocraft

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/storytold/photocraft/issues/new
- **Stars:** 82665 · **Generated:** 2026-12-02T18:51:00.767Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("FreeBSD", "Perf (nightly)", "CI")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### FreeBSD (`.github/workflows/freebsd.yml`)

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/46796313315 — dark (conclusion: `failure`), 2026-12-02 02:36 UTC
- Dark since: 2026-11-18 02:26 UTC (first run of the current streak)
- Job / step: `freebsd / FreeBSD 15 x86_64 (build + test)` → `Build and test`
- Likely cause: The action has timed out.

<details><summary>End of the job log</summary>

```
test gpu_memo::tests::changing_any_identity_field_invalidates_a_failure ... ok
test gpu_memo::tests::rejects_corrupt_oversized_and_unknown_versions ... ok
test gpu_memo::tests::retains_only_eight_newest_entries ... ok
test gpu_memo::tests::round_trip_and_remove ... ok
test gpu_status::tests::failed_preference_save_keeps_recovery_warning_open ... ok
test gpu_status::tests::gpu_tests::out_of_memory_rebuilds_the_gpu_canvas_by_itself ... ok
test gpu_status::tests::gpu_tests::retry_gpu_after_an_error_rebuilds_the_canvas_without_a_restart ... ok
##[error]The action 'Build and test' has timed out after 260 minutes.
```

</details>

### Perf (nightly) (`.github/workflows/perf-nightly.yml`)

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/46803824076 — dark (conclusion: `cancelled`), 2026-12-02 03:36 UTC
- Dark since: 2026-11-18 03:29 UTC (first run of the current streak)
- Job / step: `perf (macOS, Apple GPU)` → `Run benchmarks`
- Likely cause: The job has exceeded the maximum execution time of 2h0m0s

<details><summary>End of the job log</summary>

```
   Compiling photocraft-engine v0.23.1 (/Users/runner/work/photocraft/photocraft/crates/engine)
   Compiling photocraft-gpu v0.23.1 (/Users/runner/work/photocraft/photocraft/crates/gpu)
   Compiling kittest v0.5.0
   Compiling memory-stats v1.2.0
   Compiling open v5.4.5
   Compiling egui_kittest v0.37.0 (https://github.com/storytold/egui.git?rev=07c20531f89717e461c0f387dd1f9649553f9321#07c20531)
   Compiling photocraft-testkit v0.23.1 (/Users/runner/work/photocraft/photocraft/crates/testkit)
##[error]The operation was canceled.
```

</details>

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/46930148585 — dark (conclusion: `failure`), 2026-12-02 16:57 UTC
- Dark since: 2026-12-02 05:37 UTC (first run of the current streak)
- Job / step: `gate / test 4/4 (artcraft-k8s-main)` → `Gate`
- Likely cause: skip  panic_hunt

<details><summary>End of the job log</summary>

```
    test cmd::retouch_cmds::patch::patch_content_aware_fill_tests::content_aware_patch_fills_the_white_spot_with_its_green_surroundings_for_every_structure_and_color has been running for over 60 seconds
    (test timed out)
error: test run failed
error: ci failed at `test`
CI summary:
  FAIL  test: cargo nextest run --profile ci --binaries-metadata /home/runner/_work/photocraft/photocraft/target/nextest-archive/target/nextest/binaries-metadata.json --cargo-metadata /home/runner/_work/photocraft/photo…
  skip  panic_hunt
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining photocraft!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
