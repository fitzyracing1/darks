<!-- dark-draft: anomalyco/rune -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/rune

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/rune/issues/new
- **Stars:** 14027 · **Generated:** 2026-12-23T00:49:30.775Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on dev ("macOS tests", "Linux and Windows tests", "www")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### macOS tests (`.github/workflows/macos-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/51205215296 — dark (conclusion: `failure`), 2026-12-23 00:10 UTC
- Dark since: 2026-12-15 18:49 UTC (first run of the current streak)
- Job / step: `macOS — Shard 1 (foundation)` → `Run foundation crate tests`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
────────────
     Summary [ 103.321s] 9264 tests run: 9260 passed, 4 failed, 16 skipped
        FAIL [   0.007s] (2181/9264) rune-gpu builtin_spv::tests::flat_uber_and_effects_archives_are_word_aligned_sorted_and_valid_spirv
        FAIL [   0.010s] (2599/9264) rune-image codec_feature_tests::web_browser_feature_gates_manifest_deps_and_js_snippets
        FAIL [   0.025s] (5325/9264) rune-text layout::box_decos::tests::span_box_decorations_linear_visits_and_bit_exact_parity_across_ltr_rtl_and_bidi
        FAIL [   0.011s] (6645/9264) rune-text::shaper_hit_alloc mixed_script_variable_font_rtl_hit_performs_zero_per_run_allocations
error: test run failed
##[error]Process completed with exit code 100.
```

</details>

### Linux and Windows tests (`.github/workflows/linux-windows-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/51182983233 — dark (conclusion: `failure`), 2026-12-22 22:10 UTC
- Dark since: 2026-12-17 00:26 UTC (first run of the current streak)
- Job / step: `Windows — Shard 2a (rune-core-suite)` → `Run Shard 2a rune integration and stability tests (WARP)`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
        FAIL [   0.052s] (3045/4237) rune::runtime_input runtime::input::action::tests::continuous_actions_share_node_path_allocation
        FAIL [  10.652s] (3137/4237) rune::render_suites render::test_suites::upload_suite::windfoil_rebind_tests::windfoil_adoption_with_multiple_pages_rebinds_once_and_preserves_texels
        FAIL [   0.064s] (3193/4237) rune::runtime_input runtime::input::field_menu::spell_tests::desktop_right_click_blank_space_does_not_select_misspelled_word
        FAIL [   0.046s] (3463/4237) rune::runtime_input runtime::input::gesture::wheel::tests::forward_wheel_to_edge_reversal_and_prior_vertical_run_switch
        FAIL [   0.078s] (3605/4237) rune::runtime_input runtime::input::hover::shared_capture_tests::hover_group_shared_footer_never_flickers_during_clicks_double_clicks_and_selection
        FAIL [   0.035s] (3695/4237) rune::runtime_input runtime::input::keymap::focus_chain_tests::keymap_focus_chain_stops_cleanly_on_oob_or_cyclic_parent_links
error: test run failed
##[error]Process completed with exit code 100.
```

</details>

### www (`.github/workflows/www.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/51208345367 — dark (conclusion: `failure`), 2026-12-23 00:27 UTC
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
