<!-- dark-draft: anomalyco/rune -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/rune

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/rune/issues/new
- **Stars:** 13559 · **Generated:** 2026-12-21T18:37:09.029Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on dev ("macOS tests", "Linux and Windows tests")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### macOS tests (`.github/workflows/macos-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/50865057472 — dark (conclusion: `failure`), 2026-12-21 18:05 UTC
- Dark since: 2026-12-15 18:49 UTC (first run of the current streak)
- Job / step: `macOS — Shard 1 (foundation)` → `Run foundation crate tests`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
────────────
     Summary [  75.117s] 8407 tests run: 8403 passed, 4 failed, 16 skipped
        FAIL [   0.006s] (1954/8407) rune-gpu builtin_spv::tests::flat_uber_and_effects_archives_are_word_aligned_sorted_and_valid_spirv
        FAIL [   0.007s] (2301/8407) rune-image codec_feature_tests::web_browser_feature_gates_manifest_deps_and_js_snippets
        FAIL [   0.022s] (4817/8407) rune-text layout::box_decos::tests::span_box_decorations_linear_visits_and_bit_exact_parity_across_ltr_rtl_and_bidi
        FAIL [   0.011s] (6143/8407) rune-text::shaper_hit_alloc mixed_script_variable_font_rtl_hit_performs_zero_per_run_allocations
error: test run failed
##[error]Process completed with exit code 100.
```

</details>

### Linux and Windows tests (`.github/workflows/linux-windows-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/50842926288 — dark (conclusion: `failure`), 2026-12-21 16:11 UTC
- Dark since: 2026-12-17 00:26 UTC (first run of the current streak)
- Job / step: `Linux — Shard 4 (tools-and-matrix)` → `Run CLI, updater, ref, i18n, and psychoscript tests`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
        PASS [   0.288s] (262/262) rune-psychoscript watch::tests::watch_debounces_multi_file_ts_saves_into_single_reload
────────────
     Summary [   1.933s] 262 tests run: 259 passed, 3 failed, 0 skipped
        FAIL [   0.015s] ( 68/262) rune-psychoscript signal::tests::host_signal_fire_skips_quiet_signals_and_tracks_connect_once_and_wait
        FAIL [   0.013s] (100/262) rune-psychoscript transform::jsx::hoist_tests::jsx_numeric_text_children_match_js_string_verbatim
        FAIL [   0.017s] (172/262) rune-psychoscript ui::props::tests::percentage_sizes_equal_columns_and_aspect_ratio_layout
error: test run failed
##[error]Process completed with exit code 100.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rune!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
