<!-- dark-draft: anomalyco/rune -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/rune

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/rune/issues/new
- **Stars:** 15705 · **Generated:** 2027-01-01T18:36:02.392Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Linux and Windows tests" workflow failing on dev since 2026-12-17
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Linux and Windows tests** workflow (`.github/workflows/linux-windows-tests.yml`) on `dev` has been failing since 2026-12-17. Here is what I saw, in case it's useful:

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/53164012605 — dark (conclusion: `failure`), 2027-01-01 16:12 UTC
- Dark since: 2026-12-17 00:26 UTC (first run of the current streak)
- Job / step: `Linux — Shard 2a (rune-core-suite)` → `Run Shard 2a rune integration and stability tests (lavapipe)`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
        FAIL [   0.026s] (4130/8153) rune::runtime_tests runtime::tests::icon_playback::icon_playback_loop_modes_speed_and_anim_rate_composition
     TIMEOUT [ 300.029s] (4759/8153) rune::runtime_paint runtime::paint::keep::shift::fling_virtual_tests::virtual_rows_5001_fling_preserves_origin_steps_zero_ulp_and_zero_alloc_across_scales
     TIMEOUT [  60.012s] (4771/8153) rune::runtime_tests runtime::tests::selection_phase::every_short_sequence_of_edits_under_a_selection_leaves_what_dev_left
     TIMEOUT [  60.009s] (4772/8153) rune::runtime_tests runtime::tests::selection_phase_virtual::every_short_sequence_over_virtual_rows_leaves_what_dev_left
        FAIL [   0.012s] (7273/8153) rune::window_core window::spec::options::tests::apply_unix_app_id_sets_winit_name_with_window_precedence_and_process_fallback
     TIMEOUT [  60.005s] (8153/8153) rune::window_host_surface window::host::draw::trackpad_pacing_tests::trackpad_fling_60hz_120hz_and_lpm_has_zero_duplicate_presents_and_zero_tick_drops
error: test run failed
##[error]Process completed with exit code 100.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rune!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
