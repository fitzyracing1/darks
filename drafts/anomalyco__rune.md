<!-- dark-draft: anomalyco/rune -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/rune

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/rune/issues/new
- **Stars:** 15190 · **Generated:** 2026-12-28T18:38:22.469Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on dev ("macOS tests", "Linux and Windows tests")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### macOS tests (`.github/workflows/macos-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/52354113082 — dark (conclusion: `failure`), 2026-12-28 18:05 UTC
- Dark since: 2026-12-15 18:49 UTC (first run of the current streak)
- Job / step: `macOS — Shard 2 (rune-core-suite)` → `Run unified rune unit, integration, motion stability, and macos_harness tests`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
        FAIL [   0.088s] (14424/16285) rune::render_suites render::test_suites::layers_suite::scan_mod::tests::late_out_of_order_cached_submit_invalidates_reused_uncached_target
        FAIL [   0.070s] (14579/16285) rune::render_suites render::test_suites::upload_suite::atlas_tests::a_page_zero_growth_resends_that_page_only
        FAIL [   0.090s] (14673/16285) rune::render_suites render::test_suites::upload_suite::windfoil_rebind_tests::page_zero_growth_only_rebinds_once_for_classic_and_windfoil
        FAIL [   0.014s] (15796/16285) rune::window_host_surface window::host::draw::tests::cursor_moved_skips_redraw_within_same_hovered_row_and_keeps_quiet_timer_and_loop_frames
        FAIL [   0.019s] (15848/16285) rune::window_host_surface window::host::events::window::pointer_tests::wayland_button_target_recovers_stationary_press_after_blur_without_reviving_release_hover
        FAIL [   0.014s] (16079/16285) rune::window_host_surface window::surface::damage::occlude_tests::collect_suffix_occluders_skips_prefix_scan_when_disjoint_from_dirty_bbox
error: test run failed
##[error]Process completed with exit code 100.
```

</details>

### Linux and Windows tests (`.github/workflows/linux-windows-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/52334071415 — dark (conclusion: `failure`), 2026-12-28 16:12 UTC
- Dark since: 2026-12-17 00:26 UTC (first run of the current streak)
- Job / step: `Linux — Shard 1 (foundation)` → `Run foundation crate tests (lavapipe)`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
────────────
     Summary [  88.277s] 9908 tests run: 9904 passed, 4 failed, 16 skipped
        FAIL [   0.005s] (2241/9908) rune-gpu builtin_spv::tests::flat_uber_and_effects_archives_are_word_aligned_sorted_and_valid_spirv
        FAIL [   0.027s] (7695/9908) rune-text layout::box_decos::tests::span_box_decorations_linear_visits_and_bit_exact_parity_across_ltr_rtl_and_bidi
        FAIL [   0.018s] (8038/9908) rune-text layout::shape::append::tests::streamed_append_extends_trailing_span_and_handles_unclosed_lri
        FAIL [   0.009s] (8855/9908) rune-text::shaper_hit_alloc mixed_script_variable_font_rtl_hit_performs_zero_per_run_allocations
error: test run failed
##[error]Process completed with exit code 100.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rune!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
