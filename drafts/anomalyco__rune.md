<!-- dark-draft: anomalyco/rune -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/rune

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/rune/issues/new
- **Stars:** 15348 · **Generated:** 2026-12-30T00:49:43.865Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on dev ("Linux and Windows tests", "macOS tests")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### Linux and Windows tests (`.github/workflows/linux-windows-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/52624455647 — dark (conclusion: `failure`), 2026-12-29 22:09 UTC
- Dark since: 2026-12-17 00:26 UTC (first run of the current streak)
- Job / step: `Windows — Shard 2c (rune-core-suite)` → `Run Shard 2c rune unit and integration tests (WARP)`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
        FAIL [   0.054s] (3150/5741) rune::runtime_scroll_sel_web runtime::scroll::touch_coast_tests::slow_touch_lifts_below_min_fling_vel_stop_without_coasting
        FAIL [   0.033s] (3754/5741) rune::runtime_scroll_sel_web runtime::web::a11y::tests::mac_meta_copy_and_select_all_work_on_selectable_text
        FAIL [   0.127s] (4234/5741) rune::runtime_tests runtime::tests::glyph_replay::scrolling_replays_glyphs_it_has_drawn
        FAIL [   0.066s] (5329/5741) rune::window_host_surface window::host::gpu_loss::tests::in_render_destroy_validation_and_submit_loss_defer_teardown_until_texture_released
        FAIL [   0.060s] (5333/5741) rune::window_host_surface window::host::gpu_loss::tests::mixed_terminal_and_recover_shared_gpu_isolates_uncaptured_error_and_propagates_real_loss
        FAIL [   2.363s] (5341/5741) rune::window_host_surface window::host::gpu_loss::tests::terminal_callbacks_survive_restore_device_callbacks_and_latch_validation_and_destroy
error: test run failed
##[error]Process completed with exit code 100.
```

</details>

### macOS tests (`.github/workflows/macos-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/52643279220 — dark (conclusion: `failure`), 2026-12-30 00:10 UTC
- Dark since: 2026-12-29 20:04 UTC (first run of the current streak)
- Job / step: `macOS — Shard 2 (rune-core-suite)` → `Run unified rune unit, integration, motion stability, and macos_harness tests`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
        PASS [   0.008s] (16417/16418) rune::window_host_surface window::surface::win::tests::launcher_stale_reveal_waits_for_an_unsettled_hidden_frame
        PASS [   0.010s] (16418/16418) rune::window_host_surface window::surface::win::tests::on_ready_runs_for_a_window_launched_occluded_or_hidden
────────────
     Summary [ 386.057s] 16418 tests run: 16417 passed (1 slow), 1 failed, 39 skipped
        SLOW [  38.098s] ( 7766/16418) rune::runtime_commit runtime::commit::remount::boundary_parity_tests::fixed_scrollport_inflow_and_pinned_virtual_remounts_match_reference_bit_for_bit
        FAIL [   0.260s] (14196/16418) rune::render_suites render::test_suites::damaged_suite::effect_tests::without_effects_unchanged_or_the_opt_in_a_frame_with_slots_draws_whole
error: test run failed
##[error]Process completed with exit code 100.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rune!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
