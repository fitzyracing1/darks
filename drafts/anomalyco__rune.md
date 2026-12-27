<!-- dark-draft: anomalyco/rune -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/rune

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/rune/issues/new
- **Stars:** 14966 · **Generated:** 2026-12-27T12:38:10.107Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on dev ("macOS tests", "Linux and Windows tests", "clippy")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### macOS tests (`.github/workflows/macos-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/52105907920 — dark (conclusion: `failure`), 2026-12-27 12:05 UTC
- Dark since: 2026-12-15 18:49 UTC (first run of the current streak)
- Job / step: `macOS — Shard 1 (foundation)` → `Run foundation crate tests`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
        PASS [   0.072s] (9524/9524) rune-staging tests::write_texture_rect_writes_unaligned_subrects_without_clobbering_neighbors
────────────
     Summary [  88.451s] 9524 tests run: 9521 passed, 3 failed, 16 skipped
        FAIL [   0.008s] (2250/9524) rune-gpu builtin_spv::tests::flat_uber_and_effects_archives_are_word_aligned_sorted_and_valid_spirv
        FAIL [   0.020s] (5408/9524) rune-text layout::box_decos::tests::span_box_decorations_linear_visits_and_bit_exact_parity_across_ltr_rtl_and_bidi
        FAIL [   0.007s] (6806/9524) rune-text::shaper_hit_alloc mixed_script_variable_font_rtl_hit_performs_zero_per_run_allocations
error: test run failed
##[error]Process completed with exit code 100.
```

</details>

### Linux and Windows tests (`.github/workflows/linux-windows-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/52092820368 — dark (conclusion: `failure`), 2026-12-27 10:09 UTC
- Dark since: 2026-12-17 00:26 UTC (first run of the current streak)
- Job / step: `Linux — Shard 4 (tools-and-matrix)` → `Run CLI, updater, ref, i18n, and psychoscript tests`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
        PASS [   0.286s] (308/308) rune-psychoscript watch::tests::watch_debounces_multi_file_ts_saves_into_single_reload
────────────
     Summary [   2.495s] 308 tests run: 305 passed, 3 failed, 0 skipped
        FAIL [   0.016s] ( 77/308) rune-psychoscript signal::tests::host_signal_fire_skips_quiet_signals_and_tracks_connect_once_and_wait
        FAIL [   0.028s] ( 99/308) rune-psychoscript task::clock_tests::authoritative_zero_delay_timers_fire_once_per_poll
        FAIL [   0.014s] (119/308) rune-psychoscript transform::jsx::hoist_tests::jsx_numeric_text_children_match_js_string_verbatim
error: test run failed
##[error]Process completed with exit code 100.
```

</details>

### clippy (`.github/workflows/clippy.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/52080435691 — dark (conclusion: `failure`), 2026-12-27 08:18 UTC
- Dark since: 2026-12-27 07:58 UTC (first run of the current streak)
- Job / step: `clippy-wasm` → `Clippy wasm32 and WebGL2 disallowed APIs`
- Likely cause: error: could not compile 'rune-runtime' (lib) due to 10 previous errors; 23 warnings emitted

<details><summary>End of the job log</summary>

```
    |             ----^^^^^
    |             |
    |             help: remove this `mut`
Some errors have detailed explanations: E0425, E0599, E0603.
For more information about an error, try `rustc --explain E0425`.
warning: `rune-runtime` (lib) generated 23 warnings
error: could not compile `rune-runtime` (lib) due to 10 previous errors; 23 warnings emitted
##[error]Process completed with exit code 101.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rune!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
