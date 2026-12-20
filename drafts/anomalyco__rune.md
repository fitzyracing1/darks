<!-- dark-draft: anomalyco/rune -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/rune

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/rune/issues/new
- **Stars:** 13330 · **Generated:** 2026-12-20T18:37:50.633Z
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

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/50660658389 — dark (conclusion: `failure`), 2026-12-20 18:04 UTC
- Dark since: 2026-12-15 18:49 UTC (first run of the current streak)
- Job / step: `macOS — Shard 1 (foundation)` → `Run foundation crate tests`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
     Summary [ 104.414s] 8498 tests run: 8493 passed, 5 failed, 17 skipped
        FAIL [   0.009s] (2199/8498) rune-image codec_feature_tests::web_browser_feature_gates_manifest_deps_and_js_snippets
        FAIL [   0.039s] (4364/8498) rune-text engine::shaper::segmented_tests::mixed_16_step_seam_kerning_ligatures_styles_crlf_spacing_and_context_parity
        FAIL [   0.455s] (4442/8498) rune-text engine::shaper::segmented_tests::large_ascii_edit_headroom_avoids_doubling_cliff_and_keeps_small_and_secret_zero_overhead
        FAIL [   0.219s] (5193/8498) rune-text paragraphs::prop_wrap_evict_tests::prop_wrapped_waiting_matches_drained_oracle_0ulp_across_matrix
        FAIL [   0.008s] (6351/8498) rune-gpu builtin_spv::tests::flat_uber_and_effects_archives_are_word_aligned_sorted_and_valid_spirv
error: test run failed
##[error]Process completed with exit code 100.
```

</details>

### Linux and Windows tests (`.github/workflows/linux-windows-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/50636084826 — dark (conclusion: `failure`), 2026-12-20 14:15 UTC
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
