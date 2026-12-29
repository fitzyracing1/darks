<!-- dark-draft: anomalyco/rune -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/rune

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/rune/issues/new
- **Stars:** 15220 · **Generated:** 2026-12-29T01:00:23.114Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on dev ("macOS tests", "Linux and Windows tests", "wasm size")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### macOS tests (`.github/workflows/macos-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/52414691973 — dark (conclusion: `failure`), 2026-12-29 00:11 UTC
- Dark since: 2026-12-15 18:49 UTC (first run of the current streak)
- Job / step: `macOS — Shard 2 (rune-core-suite)` → `Run unified rune unit, integration, motion stability, and macos_harness tests`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
        FAIL [   0.069s] (14469/16334) rune::render_suites render::test_suites::layers_suite::scan_mod::tests::late_out_of_order_cached_submit_invalidates_reused_uncached_target
        FAIL [   0.070s] (14624/16334) rune::render_suites render::test_suites::upload_suite::atlas_tests::a_page_zero_growth_resends_that_page_only
        FAIL [   0.069s] (14718/16334) rune::render_suites render::test_suites::upload_suite::windfoil_rebind_tests::page_zero_growth_only_rebinds_once_for_classic_and_windfoil
        FAIL [   0.013s] (15845/16334) rune::window_host_surface window::host::draw::tests::cursor_moved_skips_redraw_within_same_hovered_row_and_keeps_quiet_timer_and_loop_frames
        FAIL [   0.012s] (15897/16334) rune::window_host_surface window::host::events::window::pointer_tests::wayland_button_target_recovers_stationary_press_after_blur_without_reviving_release_hover
        FAIL [   0.007s] (16128/16334) rune::window_host_surface window::surface::damage::occlude_tests::collect_suffix_occluders_skips_prefix_scan_when_disjoint_from_dirty_bbox
error: test run failed
##[error]Process completed with exit code 100.
```

</details>

### Linux and Windows tests (`.github/workflows/linux-windows-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/52396337547 — dark (conclusion: `failure`), 2026-12-28 22:10 UTC
- Dark since: 2026-12-17 00:26 UTC (first run of the current streak)
- Job / step: `Linux — Shard 2b (rune-core-suite)` → `Run Shard 2b rune unit and integration tests (lavapipe)`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
        FAIL [   0.227s] (7595/7606) rune::stationary_fold_paint_stability bottom_pinned_nested_growth_fold_text_stays_invariant_at_fractional_scales
        FAIL [   0.032s] (7596/7606) rune::stationary_fold_paint_stability detached_keep_on_screen_sticky_header_glyphs_stay_invariant_through_settle_and_reopen
        FAIL [   0.252s] (7597/7606) rune::stationary_fold_paint_stability bottom_pinned_reversing_fold_and_empty_body_keep_zero_subpixel_drift
        FAIL [   0.224s] (7598/7606) rune::stationary_fold_paint_stability bottom_pinned_vertical_fold_inline_image_keeps_horizontal_and_vertical_snap
        FAIL [   0.020s] (7599/7606) rune::stationary_fold_paint_stability horizontal_scroll_inline_image_glides_subpixel_on_x_and_keeps_y_snapped
        FAIL [   0.209s] (7600/7606) rune::stationary_fold_paint_stability rounded_and_feathered_folds_preserve_interior_without_bleeding_shared_edge
error: test run failed
##[error]Process completed with exit code 100.
```

</details>

### wasm size (`.github/workflows/wasm-size.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/52358934468 — dark (conclusion: `failure`), 2026-12-28 18:32 UTC
- Dark since: 2026-12-28 18:32 UTC (first run of the current streak)
- Job / step: `kit-gallery wasm size ratchet` → `Check per-crate and per-module wasm size ratchet`
- Likely cause: Wasm size ratchet: FAIL (baseline: perf/wasm-size-baseline.json, threshold: max(2%, 16,384 B))

<details><summary>End of the job log</summary>

```
    Finished `release` profile [optimized] target(s) in 3.20s
Built release in 595 s. Static folder: /home/runner/work/_temp/kit-gallery-web
Wasm size ratchet: FAIL (baseline: perf/wasm-size-baseline.json, threshold: max(2%, 16,384 B))
Regressions (2):
  crate:rune_cpu_boot: 420,904 -> 444,054 B (+23,150 B / +22.6 KiB, +5.5%; limit ±16,384 B)
  crate:rune_runtime_a11y: 387,253 -> 403,677 B (+16,424 B / +16.0 KiB, +4.2%; limit ±16,384 B)
If this growth is intentional, refresh perf/wasm-size-baseline.json with --update in the same PR.
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rune!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
