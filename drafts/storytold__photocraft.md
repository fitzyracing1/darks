<!-- dark-draft: storytold/photocraft -->
<!-- draft-state: ready -->
# Upstream issue draft: storytold/photocraft

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/storytold/photocraft/issues/new
- **Stars:** 83601 · **Generated:** 2026-12-08T06:46:47.360Z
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

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/47977786553 — dark (conclusion: `failure`), 2026-12-08 03:18 UTC
- Dark since: 2026-12-07 11:31 UTC (first run of the current streak)
- Job / step: `gate / test 3/4 (artcraft-k8s-main)` → `Gate`
- Likely cause: skip  panic_hunt

<details><summary>End of the job log</summary>

```
  FAIL  test: cargo nextest run --profile ci --binaries-metadata /home/runner/_work/photocraft/photocraft/target/nextest-archive/target/nextest/binaries-metadata.json --cargo-metadata /home/runner/_work/photocraft/photo…
    test(=gpu::explicit_flags_override_environment) |
    test(=gpu::convert_and_run_honor_gpu_flag_and_preserve_stdout_protocol) |
    test(=gpu::batch_recovers_renderer_after_failed_item_and_preserves_gpu_policy) |
    test(=gpu::serve_gpu_preserves_clean_protocol_stdout_and_drains_diagnostics_to_stderr)
  ))) & (not (binary_id(=photocraft-ui-egui)) | (binary_id(=photocraft-ui-egui) & (test(/^artboard_options_bar_tests::/) | test(/^artboards_overlap_dialog_tests::/) | test(/^artboards_to_files_types_tests::/) | test(/^a…
  skip  panic_hunt
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining photocraft!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
