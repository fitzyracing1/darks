<!-- dark-draft: anomalyco/rune -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/rune

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/rune/issues/new
- **Stars:** 14354 · **Generated:** 2026-12-24T12:38:57.998Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on dev ("macOS tests", "Linux and Windows tests", "www")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### macOS tests (`.github/workflows/macos-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/51581392340 — dark (conclusion: `failure`), 2026-12-24 12:05 UTC
- Dark since: 2026-12-15 18:49 UTC (first run of the current streak)
- Job / step: `macOS — Shard 3 (kit-and-web-apps)` → `Run rune-kit, rune-headless, rune-mermaid, rune-www, kit-gallery, rune-fx, rune-knobs, rune-perf-monitor, rune-light, and rune-theme-opencode tests`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
        FAIL [   0.109s] (2889/4712) rune-kit-core markdown::table::window_tests::streaming_800_to_801_append_avoids_doc_clone_and_measures_o1
        FAIL [   0.078s] (2976/4712) rune-kit-core markdown::wrap_diff_tests::cjk_inline_code_chains_wrap_between_spans_and_keep_find_copy_and_streaming_clean
        FAIL [   0.103s] (3003/4712) rune-kit-core media_viewer::tests::mid_gesture_mutations_slot_scoped_erasing_and_escape_wipe_callback_stay_consistent
        FAIL [   0.432s] (3399/4712) rune-kit-core scroll_bar::motion_tests::bars_that_keep_their_springs_draw_the_same_frames
        FAIL [   0.043s] (3412/4712) rune-kit-core scroll_bar::tests::kept_prepend_projects_thumb_in_the_same_frame_without_retelling_observers
        FAIL [   0.034s] (3717/4712) rune-kit-core sortable::focus_and_return_tests::focusable_sortable_slots_and_lifted_virtual_container_draw_inset_kit_focus_ring
error: test run failed
##[error]Process completed with exit code 100.
```

</details>

### Linux and Windows tests (`.github/workflows/linux-windows-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/51562776780 — dark (conclusion: `failure`), 2026-12-24 10:10 UTC
- Dark since: 2026-12-17 00:26 UTC (first run of the current streak)
- Job / step: `Windows — Shard 2c (rune-core-suite)` → `Run Shard 2c rune unit and integration tests (WARP)`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
        FAIL [   0.033s] (5143/5574) rune::window_host_surface window::host::events::window::pointer_tests::wayland_button_target_recovers_stationary_press_after_blur_without_reviving_release_hover
        FAIL [   0.075s] (5163/5574) rune::window_host_surface window::host::gpu_loss::tests::in_render_destroy_validation_and_submit_loss_defer_teardown_until_texture_released
        FAIL [   0.067s] (5167/5574) rune::window_host_surface window::host::gpu_loss::tests::mixed_terminal_and_recover_shared_gpu_isolates_uncaptured_error_and_propagates_real_loss
        FAIL [   0.325s] (5170/5574) rune::window_host_surface window::host::gpu_loss::tests::terminal_callbacks_survive_restore_device_callbacks_and_latch_validation_and_destroy
        FAIL [   0.024s] (5373/5574) rune::window_host_surface window::surface::damage::occlude_tests::collect_suffix_occluders_skips_prefix_scan_when_disjoint_from_dirty_bbox
     TIMEOUT [  60.013s] (5573/5574) rune::window_host_surface window::host::draw::trackpad_pacing_tests::trackpad_fling_60hz_120hz_and_lpm_has_zero_duplicate_presents_and_zero_tick_drops
error: test run failed
##[error]Process completed with exit code 100.
```

</details>

### www (`.github/workflows/www.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/51583048179 — dark (conclusion: `failure`), 2026-12-24 12:16 UTC
- Dark since: 2026-12-24 00:27 UTC (first run of the current streak)
- Job / step: `deploy` → `Deploy`
- Likely cause: ┌ Error

<details><summary>End of the job log</summary>

```
│ Cloudflare Workers supports assets with sizes of up to 25 MiB. We found a file
│ /home/runner/work/rune/rune/www/.cloudflare/output/v0/workers/default/assets/components/app_bg.wasm
│ with a size of 27.8 MiB.
│ Ensure all assets in your assets directory
│ "/home/runner/work/rune/rune/www/.cloudflare/output/v0/workers/default/assets"
│ conform with the Workers maximum size requirement.
└
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rune!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
