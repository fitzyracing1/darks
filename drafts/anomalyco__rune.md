<!-- dark-draft: anomalyco/rune -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/rune

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/rune/issues/new
- **Stars:** 14625 · **Generated:** 2026-12-25T18:36:20.961Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on dev ("macOS tests", "Linux and Windows tests", "www")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### macOS tests (`.github/workflows/macos-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/51826373705 — dark (conclusion: `failure`), 2026-12-25 18:04 UTC
- Dark since: 2026-12-15 18:49 UTC (first run of the current streak)
- Job / step: `macOS — Shard 2 (rune-core-suite)` → `Run unified rune unit, integration, motion stability, and macos_harness tests`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
        FAIL [   0.069s] (13898/15726) rune::render_suites render::test_suites::layers_suite::scan_mod::tests::late_out_of_order_cached_submit_invalidates_reused_uncached_target
        FAIL [   0.073s] (14052/15726) rune::render_suites render::test_suites::upload_suite::atlas_tests::a_page_zero_growth_resends_that_page_only
        FAIL [   0.065s] (14146/15726) rune::render_suites render::test_suites::upload_suite::windfoil_rebind_tests::page_zero_growth_only_rebinds_once_for_classic_and_windfoil
        FAIL [   0.013s] (15246/15726) rune::window_host_surface window::host::draw::tests::cursor_moved_skips_redraw_within_same_hovered_row_and_keeps_quiet_timer_and_loop_frames
        FAIL [   0.011s] (15294/15726) rune::window_host_surface window::host::events::window::pointer_tests::wayland_button_target_recovers_stationary_press_after_blur_without_reviving_release_hover
        FAIL [   0.007s] (15521/15726) rune::window_host_surface window::surface::damage::occlude_tests::collect_suffix_occluders_skips_prefix_scan_when_disjoint_from_dirty_bbox
error: test run failed
##[error]Process completed with exit code 100.
```

</details>

### Linux and Windows tests (`.github/workflows/linux-windows-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/51812529639 — dark (conclusion: `failure`), 2026-12-25 16:11 UTC
- Dark since: 2026-12-17 00:26 UTC (first run of the current streak)
- Job / step: `Linux — Shard 2a (rune-core-suite)` → `Run Shard 2a rune integration and stability tests (lavapipe)`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
        FAIL [   0.172s] (4664/7701) rune::runtime_tests runtime::tests::thought_sticky::nested_thought_follows_one_spring
        FAIL [   4.114s] (4685/7701) rune::runtime_tests runtime::tests::thought_sticky::nested_thought_sticky_motion
        FAIL [   0.015s] (6848/7701) rune::window_core window::spec::options::tests::apply_unix_app_id_sets_winit_name_with_window_precedence_and_process_fallback
        FAIL [   0.041s] (7228/7701) rune::window_host_surface window::host::draw::tests::cursor_moved_skips_redraw_within_same_hovered_row_and_keeps_quiet_timer_and_loop_frames
        FAIL [   0.021s] (7273/7701) rune::window_host_surface window::host::events::window::pointer_tests::wayland_button_target_recovers_stationary_press_after_blur_without_reviving_release_hover
        FAIL [   0.009s] (7500/7701) rune::window_host_surface window::surface::damage::occlude_tests::collect_suffix_occluders_skips_prefix_scan_when_disjoint_from_dirty_bbox
error: test run failed
##[error]Process completed with exit code 100.
```

</details>

### www (`.github/workflows/www.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/51827341353 — dark (conclusion: `failure`), 2026-12-25 18:12 UTC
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
