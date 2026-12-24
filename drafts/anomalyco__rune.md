<!-- dark-draft: anomalyco/rune -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/rune

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/rune/issues/new
- **Stars:** 14258 · **Generated:** 2026-12-24T00:50:04.555Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on dev ("macOS tests", "Linux and Windows tests")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### macOS tests (`.github/workflows/macos-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/51470373374 — dark (conclusion: `failure`), 2026-12-24 00:10 UTC
- Dark since: 2026-12-15 18:49 UTC (first run of the current streak)
- Job / step: `macOS — Shard 2 (rune-core-suite)` → `Run unified rune unit, integration, motion stability, and macos_harness tests`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
        FAIL [   0.094s] (13898/15726) rune::render_suites render::test_suites::layers_suite::scan_mod::tests::late_out_of_order_cached_submit_invalidates_reused_uncached_target
        FAIL [   0.092s] (14052/15726) rune::render_suites render::test_suites::upload_suite::atlas_tests::a_page_zero_growth_resends_that_page_only
        FAIL [   0.091s] (14146/15726) rune::render_suites render::test_suites::upload_suite::windfoil_rebind_tests::page_zero_growth_only_rebinds_once_for_classic_and_windfoil
        FAIL [   0.023s] (15246/15726) rune::window_host_surface window::host::draw::tests::cursor_moved_skips_redraw_within_same_hovered_row_and_keeps_quiet_timer_and_loop_frames
        FAIL [   0.022s] (15294/15726) rune::window_host_surface window::host::events::window::pointer_tests::wayland_button_target_recovers_stationary_press_after_blur_without_reviving_release_hover
        FAIL [   0.013s] (15521/15726) rune::window_host_surface window::surface::damage::occlude_tests::collect_suffix_occluders_skips_prefix_scan_when_disjoint_from_dirty_bbox
error: test run failed
##[error]Process completed with exit code 100.
```

</details>

### Linux and Windows tests (`.github/workflows/linux-windows-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/51450054487 — dark (conclusion: `failure`), 2026-12-23 22:10 UTC
- Dark since: 2026-12-17 00:26 UTC (first run of the current streak)
- Job / step: `Windows — Shard 2c (rune-core-suite)` → `Run Shard 2c rune unit and integration tests (WARP)`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
        FAIL [   0.089s] (5167/5574) rune::window_host_surface window::host::gpu_loss::tests::mixed_terminal_and_recover_shared_gpu_isolates_uncaptured_error_and_propagates_real_loss
        FAIL [   0.266s] (5170/5574) rune::window_host_surface window::host::gpu_loss::tests::terminal_callbacks_survive_restore_device_callbacks_and_latch_validation_and_destroy
        FAIL [   8.349s] (5250/5574) rune::window_host_surface window::host::render::quiet_blit_tests::active_unfocused_synthetic_present_primes_blits_and_releases_on_idle_rest
        FAIL [   0.020s] (5373/5574) rune::window_host_surface window::surface::damage::occlude_tests::collect_suffix_occluders_skips_prefix_scan_when_disjoint_from_dirty_bbox
       ABORT [   6.666s] (5573/5574) rune::window_host_surface window::surface::wide_color_tests::offscreen_rgba16float_srgb_blend_matches_sdr_and_preserves_p3_gamut
           - with code 0xc0000005: Invalid access to memory location. (os error 998)
error: test run failed
##[error]Process completed with exit code 100.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rune!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
