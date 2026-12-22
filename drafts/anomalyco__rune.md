<!-- dark-draft: anomalyco/rune -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/rune

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/rune/issues/new
- **Stars:** 13676 · **Generated:** 2026-12-22T06:43:13.671Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on dev ("macOS tests", "Linux and Windows tests")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### macOS tests (`.github/workflows/macos-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/50987134605 — dark (conclusion: `failure`), 2026-12-22 06:07 UTC
- Dark since: 2026-12-15 18:49 UTC (first run of the current streak)
- Job / step: `macOS — Shard 4 (tools-and-matrix)` → `Run CLI, updater, ref, i18n, and psychoscript tests`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
        PASS [   0.360s] (293/295) rune-cli::cli touch_bin_entries_advances_mtime_preserving_bytes_and_forces_cargo_relink_on_warm_target
        PASS [   0.239s] (294/295) rune-cli::pins_sync fetch_manifest_at_reads_cargo_toml_through_a_blob_filtered_fetch
        PASS [   2.971s] (295/295) rune-cli bundle::tests::macos_compiles_icon_composer_bundle_with_actool
────────────
     Summary [   3.042s] 295 tests run: 294 passed, 1 failed, 0 skipped
        FAIL [   0.010s] ( 29/295) rune-cli bundle::linux_tests::appimage_config_precedence_and_path_resolution
error: test run failed
##[error]Process completed with exit code 100.
```

</details>

### Linux and Windows tests (`.github/workflows/linux-windows-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/50969961351 — dark (conclusion: `failure`), 2026-12-22 04:12 UTC
- Dark since: 2026-12-17 00:26 UTC (first run of the current streak)
- Job / step: `Windows — Shard 2b (rune-core-suite)` → `Run Shard 2b rune integration and stability tests (WARP)`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
        FAIL [   0.026s] (3649/5259) rune::stationary_fold_paint_stability horizontal_scroll_inline_image_glides_subpixel_on_x_and_keeps_y_snapped
        FAIL [   0.113s] (3651/5259) rune::stationary_fold_paint_stability rounded_and_feathered_folds_preserve_interior_without_bleeding_shared_edge
     TIMEOUT [  60.018s] (4018/5259) rune::shell_desktop native_view::windows::tests::cross_process_hung_child_hwnd_resize_does_not_block_ui_thread
        FAIL [   0.353s] (4023/5259) rune::tooling_devtools tooling::headless::inspect::tests::e2e_gpu::headless_gpu_inspect_socket_setup_waker_polls_visible_and_hidden
        FAIL [   7.058s] (4396/5259) rune::tooling_devtools tooling::tests::playground_cli::a_playground_scene_renders_its_script_the_same_every_run
        FAIL [   7.298s] (5196/5259) rune::window_core window::win32::resize_sync::entry_tests::idle_compositor_reuses_capacited_drag_ring_and_switches_exact_when_active
error: test run failed
##[error]Process completed with exit code 100.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rune!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
