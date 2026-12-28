<!-- dark-draft: anomalyco/rune -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/rune

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/rune/issues/new
- **Stars:** 15127 · **Generated:** 2026-12-28T06:52:34.343Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on dev ("macOS tests", "Linux and Windows tests", "wasm size")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### macOS tests (`.github/workflows/macos-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/52237144567 — dark (conclusion: `failure`), 2026-12-28 06:09 UTC
- Dark since: 2026-12-15 18:49 UTC (first run of the current streak)
- Job / step: `macOS — Shard 2 (rune-core-suite)` → `Run unified rune unit, integration, motion stability, and macos_harness tests`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
        FAIL [   0.101s] (14301/16149) rune::render_suites render::test_suites::layers_suite::scan_mod::tests::late_out_of_order_cached_submit_invalidates_reused_uncached_target
        FAIL [   0.101s] (14455/16149) rune::render_suites render::test_suites::upload_suite::atlas_tests::a_page_zero_growth_resends_that_page_only
        FAIL [   0.102s] (14549/16149) rune::render_suites render::test_suites::upload_suite::windfoil_rebind_tests::page_zero_growth_only_rebinds_once_for_classic_and_windfoil
        FAIL [   0.022s] (15665/16149) rune::window_host_surface window::host::draw::tests::cursor_moved_skips_redraw_within_same_hovered_row_and_keeps_quiet_timer_and_loop_frames
        FAIL [   0.014s] (15716/16149) rune::window_host_surface window::host::events::window::pointer_tests::wayland_button_target_recovers_stationary_press_after_blur_without_reviving_release_hover
        FAIL [   0.012s] (15943/16149) rune::window_host_surface window::surface::damage::occlude_tests::collect_suffix_occluders_skips_prefix_scan_when_disjoint_from_dirty_bbox
error: test run failed
##[error]Process completed with exit code 100.
```

</details>

### Linux and Windows tests (`.github/workflows/linux-windows-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/52222715325 — dark (conclusion: `failure`), 2026-12-28 04:14 UTC
- Dark since: 2026-12-17 00:26 UTC (first run of the current streak)
- Job / step: `Linux — Shard 4 (tools-and-matrix)` → `Run CLI, updater, ref, i18n, and psychoscript tests`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
        PASS [   0.407s] (307/308) rune-psychoscript ui::view::tests::version_hash_shared_list_budget_strings_and_getter_errors
        PASS [   0.289s] (308/308) rune-psychoscript watch::tests::watch_debounces_multi_file_ts_saves_into_single_reload
────────────
     Summary [   2.660s] 308 tests run: 306 passed, 2 failed, 0 skipped
        FAIL [   0.015s] ( 77/308) rune-psychoscript signal::tests::host_signal_fire_skips_quiet_signals_and_tracks_connect_once_and_wait
        FAIL [   0.012s] (119/308) rune-psychoscript transform::jsx::hoist_tests::jsx_numeric_text_children_match_js_string_verbatim
error: test run failed
##[error]Process completed with exit code 100.
```

</details>

### wasm size (`.github/workflows/wasm-size.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/52197388503 — dark (conclusion: `failure`), 2026-12-28 00:46 UTC
- Dark since: 2026-12-28 00:46 UTC (first run of the current streak)
- Job / step: `kit-gallery wasm size ratchet` → `Check per-crate and per-module wasm size ratchet`
- Likely cause: Wasm size ratchet: FAIL (baseline: perf/wasm-size-baseline.json, threshold: max(2%, 16,384 B))

<details><summary>End of the job log</summary>

```
    Finished `release` profile [optimized] target(s) in 2.47s
Built release in 421 s. Static folder: /home/runner/work/_temp/kit-gallery-web
Wasm size ratchet: FAIL (baseline: perf/wasm-size-baseline.json, threshold: max(2%, 16,384 B))
Regressions (2):
  crate:rune_runtime_paint: 836,895 -> 876,590 B (+39,695 B / +38.8 KiB, +4.7%; limit ±16,737 B)
  crate:rune_paint: 117,492 -> 135,802 B (+18,310 B / +17.9 KiB, +15.6%; limit ±16,384 B)
If this growth is intentional, refresh perf/wasm-size-baseline.json with --update in the same PR.
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rune!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
