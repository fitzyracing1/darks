<!-- dark-draft: storytold/photocraft -->
<!-- draft-state: ready -->
# Upstream issue draft: storytold/photocraft

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/storytold/photocraft/issues/new
- **Stars:** 83554 · **Generated:** 2026-12-08T00:53:55.442Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 4 workflows dark on main ("FreeBSD", "Perf (nightly)", "CI", +1 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### FreeBSD (`.github/workflows/freebsd.yml`)

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/47735830466 — dark (conclusion: `failure`), 2026-12-07 02:28 UTC
- Dark since: 2026-12-05 02:26 UTC (first run of the current streak)
- Job / step: `freebsd / FreeBSD 15 x86_64 (build + test)` → `Build and test`
- Likely cause: The action has timed out.

<details><summary>End of the job log</summary>

```
test new_doc_remember_tests::new_document_starts_from_the_last_settings ... ok
test move_shift_diagonal_tests::shift_drag_locks_to_the_eight_directions_and_alt_copies_along_them ... ok
test new_layer_button_tests::ctrl_alt_footer_keeps_its_earlier_placement_inside_a_collapsed_artboard ... ok
test new_layer_button_tests::alt_footer_places_above_a_collapsed_artboard_as_the_menu_does ... ok
error: test failed, to rerun pass `-p photocraft-ui-egui --lib`
Caused by:
  process didn't exit successfully: `/var/tmp/craft-target/debug/build/photocraft-ui-egui/c87c137dfc6b192b/out/photocraft_ui_egui-c87c137dfc6b192b` (signal: 9, SIGKILL: kill)
##[error]Process completed with exit code 101.
```

</details>

### Perf (nightly) (`.github/workflows/perf-nightly.yml`)

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/47743058508 — dark (conclusion: `cancelled`), 2026-12-07 03:32 UTC
- Dark since: 2026-12-05 03:29 UTC (first run of the current streak)
- Job / step: `perf (macOS, Apple GPU)` → `Run benchmarks`
- Likely cause: The job has exceeded the maximum execution time of 2h0m0s

<details><summary>End of the job log</summary>

```
   Compiling photocraft-engine-paint v0.24.2 (/Users/runner/work/photocraft/photocraft/crates/engine-paint)
   Compiling kittest v0.5.0
   Compiling open v5.4.5
   Compiling memory-stats v1.2.0
   Compiling photocraft-testkit v0.24.2 (/Users/runner/work/photocraft/photocraft/crates/testkit)
   Compiling egui_kittest v0.37.0 (https://github.com/storytold/egui.git?rev=079906a4e03f06680c1e971808416a25827c6685#079906a4)
   Compiling photocraft-engine v0.24.2 (/Users/runner/work/photocraft/photocraft/crates/engine)
##[error]The operation was canceled.
```

</details>

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/47932018300 — dark (conclusion: `failure`), 2026-12-07 22:15 UTC
- Dark since: 2026-12-07 11:31 UTC (first run of the current streak)
- Job / step: `gate / test 4/4 (artcraft-k8s-main)` → `Gate`
- Likely cause: skip  panic_hunt

<details><summary>End of the job log</summary>

```
  FAIL  test: cargo nextest run --profile ci --binaries-metadata /home/runner/_work/photocraft/photocraft/target/nextest-archive/target/nextest/binaries-metadata.json --cargo-metadata /home/runner/_work/photocraft/photo…
    test(=gpu::explicit_flags_override_environment) |
    test(=gpu::convert_and_run_honor_gpu_flag_and_preserve_stdout_protocol) |
    test(=gpu::batch_recovers_renderer_after_failed_item_and_preserves_gpu_policy) |
    test(=gpu::serve_gpu_preserves_clean_protocol_stdout_and_drains_diagnostics_to_stderr)
  ))) & (not (binary_id(=photocraft-ui-egui)) | (binary_id(=photocraft-ui-egui) & (test(/^app::/) | test(/^artboard_options_bar_tests::/) | test(/^artboards_to_files_background_tests::/) | test(/^background_eraser_toler…
  skip  panic_hunt
##[error]Process completed with exit code 1.
```

</details>

### SonarCloud (`.github/workflows/sonarcloud.yml`)

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/47902072358 — dark (conclusion: `failure`), 2026-12-07 19:40 UTC
- Dark since: 2026-12-07 19:40 UTC (first run of the current streak)
- Job / step: `sonarcloud / SonarCloud Scan` → `Fail on Rust shard test failures`
- Likely cause: Coverage shard 4 tests failed (exit 100); analysis was still uploaded

<details><summary>End of the job log</summary>

```
20:40:03.847 INFO  Successfully sent architecture data
20:40:03.847 INFO  ------------- Upload SCA dependency files
20:40:05.391 INFO  Sensor cache published successfully
20:40:07.338 INFO  Analysis total time: 4:49.856 min
20:40:07.340 INFO  SonarScanner Engine completed successfully
20:40:07.533 INFO  EXECUTION SUCCESS
20:40:07.534 INFO  Total time: 4:56.603s
##[error]Coverage shard 1 tests failed (exit 100); analysis was still uploaded
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining photocraft!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
