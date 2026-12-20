<!-- dark-draft: anomalyco/rune -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/rune

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/rune/issues/new
- **Stars:** 13265 · **Generated:** 2026-12-20T12:37:03.294Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on dev ("macOS tests", "Linux and Windows tests")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### macOS tests (`.github/workflows/macos-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/50622747390 — dark (conclusion: `failure`), 2026-12-20 12:05 UTC
- Dark since: 2026-12-15 18:49 UTC (first run of the current streak)
- Job / step: `macOS — Shard 1 (foundation)` → `Run foundation crate tests`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
     Summary [  90.934s] 8384 tests run: 8379 passed, 5 failed, 17 skipped
        FAIL [   0.017s] (2151/8384) rune-image codec_feature_tests::web_browser_feature_gates_manifest_deps_and_js_snippets
        FAIL [   0.048s] (4280/8384) rune-text engine::shaper::segmented_tests::mixed_16_step_seam_kerning_ligatures_styles_crlf_spacing_and_context_parity
        FAIL [   0.636s] (4390/8384) rune-text engine::shaper::segmented_tests::large_ascii_edit_headroom_avoids_doubling_cliff_and_keeps_small_and_secret_zero_overhead
        FAIL [   0.222s] (5093/8384) rune-text paragraphs::prop_wrap_evict_tests::prop_wrapped_waiting_matches_drained_oracle_0ulp_across_matrix
        FAIL [   0.008s] (6237/8384) rune-gpu builtin_spv::tests::flat_uber_and_effects_archives_are_word_aligned_sorted_and_valid_spirv
error: test run failed
##[error]Process completed with exit code 100.
```

</details>

### Linux and Windows tests (`.github/workflows/linux-windows-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/50600514739 — dark (conclusion: `failure`), 2026-12-20 08:13 UTC
- Dark since: 2026-12-17 00:26 UTC (first run of the current streak)
- Job / step: `Windows — Shard 1 (foundation)` → `Run foundation crate tests (WARP)`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
        FAIL [   0.129s] (6503/8410) rune-text engine::shaper::segmented_tests::mixed_16_step_seam_kerning_ligatures_styles_crlf_spacing_and_context_parity
        FAIL [   1.255s] (6549/8410) rune-text engine::shaper::segmented_tests::large_ascii_edit_headroom_avoids_doubling_cliff_and_keeps_small_and_secret_zero_overhead
        FAIL [   0.098s] (7210/8410) rune-text paragraphs::keying::same_rev_diff_tests::same_rev_pending_direct_edits_reuse_and_match_cold
        FAIL [   0.737s] (7312/8410) rune-text paragraphs::prop_wrap_evict_tests::prop_wrapped_waiting_matches_drained_oracle_0ulp_across_matrix
        FAIL [   0.021s] (8057/8410) rune-transfer clipboard::windows::win32::tests::owner_window_contract_sets_owner_preserves_data_and_destroys_hwnd_on_drop
        FAIL [   0.025s] (8058/8410) rune-transfer clipboard::windows::win32::tests::win32_round_trips_text_secret_html_image_files_offer_and_clear
error: test run failed
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rune!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
