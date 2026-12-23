<!-- dark-draft: anomalyco/rune -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/rune

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/rune/issues/new
- **Stars:** 14220 · **Generated:** 2026-12-23T18:36:51.411Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on dev ("macOS tests", "Linux and Windows tests", "www")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### macOS tests (`.github/workflows/macos-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/51402091085 — dark (conclusion: `failure`), 2026-12-23 18:04 UTC
- Dark since: 2026-12-15 18:49 UTC (first run of the current streak)
- Job / step: `macOS — Shard 2 (rune-core-suite)` → `Run unified rune unit, integration, motion stability, and macos_harness tests`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
        FAIL [   0.071s] (13898/15726) rune::render_suites render::test_suites::layers_suite::scan_mod::tests::late_out_of_order_cached_submit_invalidates_reused_uncached_target
        FAIL [   0.075s] (14052/15726) rune::render_suites render::test_suites::upload_suite::atlas_tests::a_page_zero_growth_resends_that_page_only
        FAIL [   0.067s] (14146/15726) rune::render_suites render::test_suites::upload_suite::windfoil_rebind_tests::page_zero_growth_only_rebinds_once_for_classic_and_windfoil
        FAIL [   0.014s] (15246/15726) rune::window_host_surface window::host::draw::tests::cursor_moved_skips_redraw_within_same_hovered_row_and_keeps_quiet_timer_and_loop_frames
        FAIL [   0.011s] (15294/15726) rune::window_host_surface window::host::events::window::pointer_tests::wayland_button_target_recovers_stationary_press_after_blur_without_reviving_release_hover
        FAIL [   0.009s] (15521/15726) rune::window_host_surface window::surface::damage::occlude_tests::collect_suffix_occluders_skips_prefix_scan_when_disjoint_from_dirty_bbox
error: test run failed
##[error]Process completed with exit code 100.
```

</details>

### Linux and Windows tests (`.github/workflows/linux-windows-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/51378486851 — dark (conclusion: `failure`), 2026-12-23 16:12 UTC
- Dark since: 2026-12-17 00:26 UTC (first run of the current streak)
- Job / step: `Windows — Shard 1 (foundation)` → `Run foundation crate tests (WARP)`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
        FAIL [   0.026s] (3159/9396) rune-image codec_feature_tests::web_browser_feature_gates_manifest_deps_and_js_snippets
        FAIL [   0.474s] (6600/9396) rune-render-fx layers::scan::reuse::tests::spatial_id_layer_reuses_unchanged_and_invalidates_on_slot_chain_or_shrink
        FAIL [   0.025s] (7467/9396) rune-text layout::box_decos::tests::span_box_decorations_linear_visits_and_bit_exact_parity_across_ltr_rtl_and_bidi
        FAIL [   0.016s] (7568/9396) rune-text layout::cache::tests::rest_releases_direct_write_faces_and_sources_and_reloads_lazily
        FAIL [   0.053s] (8082/9396) rune-text paragraphs::keying::same_rev_diff_tests::same_rev_pending_direct_edits_reuse_and_match_cold
        FAIL [   0.011s] (8597/9396) rune-text::shaper_hit_alloc mixed_script_variable_font_rtl_hit_performs_zero_per_run_allocations
error: test run failed
##[error]Process completed with exit code 1.
```

</details>

### www (`.github/workflows/www.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/51403836266 — dark (conclusion: `failure`), 2026-12-23 18:13 UTC
- Dark since: 2026-12-23 00:27 UTC (first run of the current streak)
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
