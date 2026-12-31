<!-- dark-draft: anomalyco/rune -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/rune

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/rune/issues/new
- **Stars:** 15496 · **Generated:** 2026-12-31T00:48:19.808Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Linux and Windows tests" workflow failing on dev since 2026-12-17
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Linux and Windows tests** workflow (`.github/workflows/linux-windows-tests.yml`) on `dev` has been failing since 2026-12-17. Here is what I saw, in case it's useful:

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/52850207132 — dark (conclusion: `failure`), 2026-12-30 22:10 UTC
- Dark since: 2026-12-17 00:26 UTC (first run of the current streak)
- Job / step: `Linux — Shard 2b (rune-core-suite)` → `Run Shard 2b rune unit and integration tests (lavapipe)`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
        FAIL [   0.741s] (4206/7684) rune::render_suites render::test_suites::upload_suite::windfoil_rebind_tests::windfoil_adoption_with_multiple_pages_rebinds_once_and_preserves_texels
        FAIL [   0.034s] (4672/7684) rune::runtime_input runtime::input::gesture::wheel::tests::forward_wheel_to_edge_reversal_and_prior_vertical_run_switch
        FAIL [   0.030s] (5886/7684) rune::runtime_misc runtime::frame::idle_paint::draw_tests::pull_video_surface_stays_gated_for_idle_skip_and_loop_step
        FAIL [   0.089s] (6701/7684) rune::runtime_scroll_sel_web runtime::scroll::fling::decel_tests::tx_fling_with_constant_deceleration_matches_exact_analytic_travel_and_duration
        FAIL [   0.062s] (6922/7684) rune::runtime_scroll_sel_web runtime::scroll::touch_coast_tests::slow_touch_lifts_below_min_fling_vel_stop_without_coasting
        FAIL [   0.030s] (7529/7684) rune::runtime_scroll_sel_web runtime::web::a11y::tests::mac_meta_copy_and_select_all_work_on_selectable_text
error: test run failed
##[error]Process completed with exit code 100.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rune!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
