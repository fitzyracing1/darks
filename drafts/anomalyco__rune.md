<!-- dark-draft: anomalyco/rune -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/rune

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/rune/issues/new
- **Stars:** 15024 · **Generated:** 2026-12-27T18:35:37.214Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on dev ("macOS tests", "Linux and Windows tests")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### macOS tests (`.github/workflows/macos-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/52149534247 — dark (conclusion: `failure`), 2026-12-27 18:04 UTC
- Dark since: 2026-12-15 18:49 UTC (first run of the current streak)
- Job / step: `macOS — Shard 1 (foundation)` → `Run foundation crate tests`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
     Summary [  97.862s] 9552 tests run: 9547 passed, 5 failed, 16 skipped
        FAIL [   0.008s] (2257/9552) rune-gpu builtin_spv::tests::flat_uber_and_effects_archives_are_word_aligned_sorted_and_valid_spirv
        FAIL [   0.013s] (5158/9552) rune-text fonts_tests::family_size_adjust_tests::emoji_family_size_adjust_scales_draw_size_and_advance_without_changing_line_height
        FAIL [   0.026s] (5424/9552) rune-text layout::box_decos::tests::span_box_decorations_linear_visits_and_bit_exact_parity_across_ltr_rtl_and_bidi
        FAIL [   0.014s] (5847/9552) rune-text layout::shape::append::tests::streamed_append_extends_trailing_span_and_handles_unclosed_lri
        FAIL [   0.010s] (6835/9552) rune-text::shaper_hit_alloc mixed_script_variable_font_rtl_hit_performs_zero_per_run_allocations
error: test run failed
##[error]Process completed with exit code 100.
```

</details>

### Linux and Windows tests (`.github/workflows/linux-windows-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/52135509520 — dark (conclusion: `failure`), 2026-12-27 16:10 UTC
- Dark since: 2026-12-17 00:26 UTC (first run of the current streak)
- Job / step: `Linux — Shard 4 (tools-and-matrix)` → `Run CLI, updater, ref, i18n, and psychoscript tests`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
        PASS [   0.276s] (307/308) rune-psychoscript ui::view::tests::version_hash_shared_list_budget_strings_and_getter_errors
        PASS [   0.282s] (308/308) rune-psychoscript watch::tests::watch_debounces_multi_file_ts_saves_into_single_reload
────────────
     Summary [   2.265s] 308 tests run: 306 passed, 2 failed, 0 skipped
        FAIL [   0.009s] ( 77/308) rune-psychoscript signal::tests::host_signal_fire_skips_quiet_signals_and_tracks_connect_once_and_wait
        FAIL [   0.009s] (119/308) rune-psychoscript transform::jsx::hoist_tests::jsx_numeric_text_children_match_js_string_verbatim
error: test run failed
##[error]Process completed with exit code 100.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rune!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
