<!-- dark-draft: anomalyco/rune -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/rune

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/rune/issues/new
- **Stars:** 13967 · **Generated:** 2026-12-22T18:36:40.640Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on dev ("macOS tests", "Linux and Windows tests")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### macOS tests (`.github/workflows/macos-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/51131220799 — dark (conclusion: `failure`), 2026-12-22 18:05 UTC
- Dark since: 2026-12-15 18:49 UTC (first run of the current streak)
- Job / step: `macOS — Shard 4 (tools-and-matrix)` → `Run CLI, updater, ref, i18n, and psychoscript tests`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
        PASS [   0.535s] (313/315) rune-cli::cli touch_bin_entries_advances_mtime_preserving_bytes_and_forces_cargo_relink_on_warm_target
        PASS [   0.384s] (314/315) rune-cli::pins_sync fetch_manifest_at_reads_cargo_toml_through_a_blob_filtered_fetch
        PASS [   3.193s] (315/315) rune-cli bundle::tests::macos_compiles_icon_composer_bundle_with_actool
────────────
     Summary [   3.268s] 315 tests run: 314 passed, 1 failed, 0 skipped
        FAIL [   0.011s] ( 30/315) rune-cli bundle::linux_tests::appimage_config_precedence_and_path_resolution
error: test run failed
##[error]Process completed with exit code 100.
```

</details>

### Linux and Windows tests (`.github/workflows/linux-windows-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/51106024477 — dark (conclusion: `failure`), 2026-12-22 16:12 UTC
- Dark since: 2026-12-17 00:26 UTC (first run of the current streak)
- Job / step: `Windows — Shard 2c (rune-core-suite)` → `Run Shard 2c rune unit and integration tests (WARP)`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
        FAIL [   0.110s] (5159/5570) rune::window_host_surface window::host::gpu_loss::tests::in_render_destroy_validation_and_submit_loss_defer_teardown_until_texture_released
        FAIL [   0.066s] (5163/5570) rune::window_host_surface window::host::gpu_loss::tests::mixed_terminal_and_recover_shared_gpu_isolates_uncaptured_error_and_propagates_real_loss
        FAIL [   0.334s] (5166/5570) rune::window_host_surface window::host::gpu_loss::tests::terminal_callbacks_survive_restore_device_callbacks_and_latch_validation_and_destroy
        FAIL [  10.338s] (5246/5570) rune::window_host_surface window::host::render::quiet_blit_tests::active_unfocused_synthetic_present_primes_blits_and_releases_on_idle_rest
        FAIL [   0.025s] (5369/5570) rune::window_host_surface window::surface::damage::occlude_tests::collect_suffix_occluders_skips_prefix_scan_when_disjoint_from_dirty_bbox
     TIMEOUT [  60.017s] (5569/5570) rune::window_host_surface window::host::draw::trackpad_pacing_tests::trackpad_fling_60hz_120hz_and_lpm_has_zero_duplicate_presents_and_zero_tick_drops
error: test run failed
##[error]Process completed with exit code 100.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rune!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
