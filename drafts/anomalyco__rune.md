<!-- dark-draft: anomalyco/rune -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/rune

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/rune/issues/new
- **Stars:** 15674 · **Generated:** 2027-01-01T12:38:51.375Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on dev ("Linux and Windows tests", "macOS tests", "wasm size")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### Linux and Windows tests (`.github/workflows/linux-windows-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/53123837026 — dark (conclusion: `failure`), 2027-01-01 10:11 UTC
- Dark since: 2026-12-17 00:26 UTC (first run of the current streak)
- Job / step: `Linux — Shard 3 (kit-and-web-apps)` → `Run rune-kit, rune-headless, rune-mermaid, rune-www, kit-gallery, rune-fx, rune-knobs, rune-perf-monitor, rune-light, and rune-theme-opencode tests`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
        FAIL [   3.659s] (  11/4941) kit-gallery gallery_tests::pinned_default_look_baseline
        FAIL [   0.508s] (1353/4941) rune-kit::integration table_virtual_columns::keyboard_focus_and_caret_browsing_survive_horizontal_scroll_out_of_view
        FAIL [   0.031s] (1544/4941) rune-kit::markdown markdown_hard_breaks::selection_geometry_and_drag_across_soft_break_lines
        FAIL [   0.170s] (1985/4941) rune-kit-core containers::rolling_text::tests::rolled_digits_keep_identical_baseline_at_fractional_scales
        FAIL [   0.112s] (2984/4941) rune-kit-core markdown::table::motion_tests::entry_tests::streamed_value_appended_during_a_wrap_keeps_the_prefix_on_its_arc
        FAIL [   0.217s] (4398/4941) rune-light::render targets::without_gi_nothing_gi_is_allocated_or_recorded
error: test run failed
##[error]Process completed with exit code 100.
```

</details>

### macOS tests (`.github/workflows/macos-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/53136035423 — dark (conclusion: `failure`), 2027-01-01 12:06 UTC
- Dark since: 2027-01-01 06:07 UTC (first run of the current streak)
- Job / step: `macOS — Shard 2 (rune-core-suite)` → `Run unified rune unit, integration, motion stability, and macos_harness tests`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
        PASS [   0.014s] (16741/16742) rune::window_host_surface window::surface::win::tests::launcher_stale_reveal_waits_for_an_unsettled_hidden_frame
        PASS [   0.013s] (16742/16742) rune::window_host_surface window::surface::win::tests::on_ready_runs_for_a_window_launched_occluded_or_hidden
────────────
     Summary [ 357.981s] 16742 tests run: 16741 passed (1 slow), 1 failed, 39 skipped
        SLOW [  33.298s] ( 7938/16742) rune::runtime_commit runtime::commit::remount::boundary_parity_tests::fixed_scrollport_inflow_and_pinned_virtual_remounts_match_reference_bit_for_bit
        FAIL [   2.122s] ( 1347/16742) rune::host_app_input text::pixel_compare::tests::macos_smoothing_stays_near_smoothed_coretext
error: test run failed
##[error]Process completed with exit code 100.
```

</details>

### wasm size (`.github/workflows/wasm-size.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/53101851111 — dark (conclusion: `failure`), 2027-01-01 06:39 UTC
- Dark since: 2027-01-01 06:39 UTC (first run of the current streak)
- Job / step: `kit-gallery wasm size ratchet` → `Check per-crate and per-module wasm size ratchet`
- Likely cause: Wasm size ratchet: FAIL (baseline: perf/wasm-size-baseline.json, threshold: max(2%, 16,384 B))

<details><summary>End of the job log</summary>

```
   Compiling spell-wasm v0.1.0 (/home/runner/work/rune/rune/tools/spell-wasm)
    Finished `release` profile [optimized] target(s) in 3.01s
Built release in 521 s. Static folder: /home/runner/work/_temp/kit-gallery-web
Wasm size ratchet: FAIL (baseline: perf/wasm-size-baseline.json, threshold: max(2%, 16,384 B))
Regressions (1):
  crate:rune_runtime_paint: 900,402 -> 927,971 B (+27,569 B / +26.9 KiB, +3.1%; limit ±18,008 B)
If this growth is intentional, refresh perf/wasm-size-baseline.json with --update in the same PR.
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rune!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
