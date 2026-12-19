<!-- dark-draft: anomalyco/rune -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/rune

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/rune/issues/new
- **Stars:** 12262 · **Generated:** 2026-12-19T06:41:04.461Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on dev ("macOS tests", "Linux and Windows tests")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### macOS tests (`.github/workflows/macos-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/50452419522 — dark (conclusion: `failure`), 2026-12-19 06:06 UTC
- Dark since: 2026-12-15 18:49 UTC (first run of the current streak)
- Job / step: `macOS — Shard 3 (kit-and-web-apps)` → `Run rune-kit, rune-headless, rune-mermaid, rune-www, and kit-gallery tests`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
        FAIL [   0.020s] (1273/3968) rune-kit::markdown markdown::style_builders_override_kit_tokens
        FAIL [   0.014s] (1366/3968) rune-kit::markdown markdown_table_card::an_outlined_table_header_rounds_inside_the_outline
        FAIL [   0.063s] (1740/3968) rune-kit-core containers::table::resize_key_tests::keyboard_resize_pair_flex_uses_current_widths_after_viewport_reflow
        FAIL [   0.157s] (1984/3968) rune-kit-core controls::switch::tests::focused_switch_in_retained_region_splices_on_click_and_space
        FAIL [   0.052s] (2432/3968) rune-kit-core markdown::render::code::tests::table_radius_applies_across_outlined_framed_scroll_wide_hover_and_plan
        FAIL [   0.038s] (3092/3968) rune-kit-core scroll_bar::tests::kept_prepend_projects_thumb_in_the_same_frame_without_retelling_observers
error: test run failed
##[error]Process completed with exit code 100.
```

</details>

### Linux and Windows tests (`.github/workflows/linux-windows-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/50430244034 — dark (conclusion: `failure`), 2026-12-19 02:13 UTC
- Dark since: 2026-12-17 00:26 UTC (first run of the current streak)
- Job / step: `Windows — Shard 2 (rune-core-suite)` → `Run unified rune unit, integration, and motion stability tests (WARP)`
- Likely cause: The job has exceeded the maximum execution time of 2h0m0s

<details><summary>End of the job log</summary>

```
    |
    = note: `#[warn(dropping_copy_types)]` on by default
help: use `let _ = ...` to ignore the expression or result
    |
323 -             drop(crate::input::host_events::ime_area_window(rt.core()));
323 +             let _ = crate::input::host_events::ime_area_window(rt.core());
    |
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rune!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
