<!-- dark-draft: anomalyco/rune -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/rune

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/rune/issues/new
- **Stars:** 15426 · **Generated:** 2026-12-30T12:38:18.117Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Linux and Windows tests" workflow failing on dev since 2026-12-17
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Linux and Windows tests** workflow (`.github/workflows/linux-windows-tests.yml`) on `dev` has been failing since 2026-12-17. Here is what I saw, in case it's useful:

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/52728106221 — dark (conclusion: `failure`), 2026-12-30 10:10 UTC
- Dark since: 2026-12-17 00:26 UTC (first run of the current streak)
- Job / step: `Linux — Shard 3 (kit-and-web-apps)` → `Run rune-kit, rune-headless, rune-mermaid, rune-www, kit-gallery, rune-fx, rune-knobs, rune-perf-monitor, rune-light, and rune-theme-opencode tests`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
        FAIL [   0.209s] (1351/4908) rune-kit::integration table_virtual_columns::keyboard_focus_and_caret_browsing_survive_horizontal_scroll_out_of_view
        FAIL [   0.021s] (1542/4908) rune-kit::markdown markdown_hard_breaks::selection_geometry_and_drag_across_soft_break_lines
        FAIL [   0.095s] (1983/4908) rune-kit-core containers::rolling_text::tests::rolled_digits_keep_identical_baseline_at_fractional_scales
        FAIL [   0.067s] (2971/4908) rune-kit-core markdown::table::motion_tests::entry_tests::streamed_value_appended_during_a_wrap_keeps_the_prefix_on_its_arc
        FAIL [   0.218s] (3995/4908) rune-kit-core swipe_row::tests::touch_partial_swipe_reveals_actions_and_switches_single_open_row
        FAIL [   0.148s] (4367/4908) rune-light::render targets::without_gi_nothing_gi_is_allocated_or_recorded
error: test run failed
##[error]Process completed with exit code 100.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rune!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
