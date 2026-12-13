<!-- dark-draft: storytold/photocraft -->
<!-- draft-state: ready -->
# Upstream issue draft: storytold/photocraft

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/storytold/photocraft/issues/new
- **Stars:** 84338 · **Generated:** 2026-12-13T12:43:40.955Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 4 workflows dark on main ("FreeBSD", "Perf (nightly)", "SonarCloud", +1 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### FreeBSD (`.github/workflows/freebsd.yml`)

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/49056821778 — dark (conclusion: `failure`), 2026-12-13 02:31 UTC
- Dark since: 2026-12-05 02:26 UTC (first run of the current streak)
- Job / step: `freebsd / FreeBSD 15 x86_64 (build + test)` → `Build and test`
- Likely cause: The action has timed out.

<details><summary>End of the job log</summary>

```
assertion `left == right` failed
  left: {"": true, "edit.assignProfile": true, "edit.autoAlignLayers": false, "edit.autoBlendLayers": false, "edit.checkSpelling": true, "edit.clear": true, "edit.colorSettings": true, "edit.contentAwareFill": false, "e…
 right: {"": true, "edit.assignProfile": true, "edit.autoAlignLayers": false, "edit.autoBlendLayers": false, "edit.checkSpelling": true, "edit.clear": true, "edit.colorSettings": true, "edit.contentAwareFill": false, "e…
failures:
    menus::perspective_crop_menu_states_tests::a_complete_quad_gates_file_and_window_actions_until_cleared
test result: FAILED. 8707 passed; 1 failed; 5 ignored; 0 measured; 0 filtered out; finished in 1548.12s
error: test failed, to rerun pass `-p photocraft-ui-egui --lib`
##[error]Process completed with exit code 101.
```

</details>

### Perf (nightly) (`.github/workflows/perf-nightly.yml`)

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/49062349212 — dark (conclusion: `cancelled`), 2026-12-13 03:36 UTC
- Dark since: 2026-12-05 03:29 UTC (first run of the current streak)
- Job / step: `perf (macOS, Apple GPU)` → `Run benchmarks`
- Likely cause: The job has exceeded the maximum execution time of 2h0m0s

<details><summary>End of the job log</summary>

```
   Compiling photocraft-engine-vector v0.24.6 (/Users/runner/work/photocraft/photocraft/crates/engine-vector)
   Compiling photocraft-engine v0.24.6 (/Users/runner/work/photocraft/photocraft/crates/engine)
   Compiling kittest v0.5.0
   Compiling memory-stats v1.2.0
   Compiling open v5.4.5
   Compiling egui_kittest v0.37.0 (https://github.com/storytold/egui.git?rev=c81dc5608eb54a4c3ab3894ac1bc4401a1c1befe#c81dc560)
   Compiling photocraft-testkit v0.24.6 (/Users/runner/work/photocraft/photocraft/crates/testkit)
##[error]The operation was canceled.
```

</details>

### SonarCloud (`.github/workflows/sonarcloud.yml`)

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/49015713773 — dark (conclusion: `failure`), 2026-12-12 19:22 UTC
- Dark since: 2026-12-12 11:08 UTC (first run of the current streak)
- Job / step: `sonarcloud / SonarCloud Scan` → `Fail on Rust shard test failures`
- Likely cause: Coverage shard 2 tests failed (exit 100)

<details><summary>End of the job log</summary>

```
20:44:48.846 INFO  ------------- Upload SCA dependency files
20:44:50.277 INFO  Successfully sent architecture data
20:44:51.618 INFO  Sensor cache published successfully
20:44:54.541 INFO  Analysis total time: 4:54.174 min
20:44:54.545 INFO  SonarScanner Engine completed successfully
20:44:54.654 INFO  EXECUTION SUCCESS
20:44:54.655 INFO  Total time: 5:00.353s
##[error]Coverage shard 2 tests failed (exit 100)
```

</details>

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/49061180609 — dark (conclusion: `failure`), 2026-12-13 03:22 UTC
- Dark since: 2026-12-13 03:22 UTC (first run of the current streak)
- Job / step: `gate / test 4/4 (artcraft-k8s-main)` → `Gate`
- Likely cause: skip  panic_hunt

<details><summary>End of the job log</summary>

```
  FAIL  test: cargo nextest run --profile ci --binaries-metadata /home/runner/_work/photocraft/photocraft/target/nextest-archive/target/nextest/binaries-metadata.json --cargo-metadata /home/runner/_work/photocraft/photo…
    test(=gpu::explicit_flags_override_environment) |
    test(=gpu::convert_and_run_honor_gpu_flag_and_preserve_stdout_protocol) |
    test(=gpu::batch_recovers_renderer_after_failed_item_and_preserves_gpu_policy) |
    test(=gpu::serve_gpu_preserves_clean_protocol_stdout_and_drains_diagnostics_to_stderr)
  ))) & (not (binary_id(=photocraft-ui-egui)) | (binary_id(=photocraft-ui-egui) & (test(/^alpha_channel_swatch_pair_tests::/) | test(/^alt_click_tests::/) | test(/^artboards_export_options_dialog_tests::/) | test(/^artb…
  skip  panic_hunt
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining photocraft!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
