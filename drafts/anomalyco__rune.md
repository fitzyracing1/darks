<!-- dark-draft: anomalyco/rune -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/rune

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/rune/issues/new
- **Stars:** 14900 · **Generated:** 2026-12-27T06:41:00.095Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on dev ("macOS tests", "Linux and Windows tests")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### macOS tests (`.github/workflows/macos-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/52066664826 — dark (conclusion: `failure`), 2026-12-27 06:06 UTC
- Dark since: 2026-12-15 18:49 UTC (first run of the current streak)
- Job / step: `macOS — Shard 4 (tools-and-matrix)` → `Run CLI, updater, ref, i18n, and psychoscript tests`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
        PASS [   0.467s] (329/331) rune-cli::cli touch_bin_entries_advances_mtime_preserving_bytes_and_forces_cargo_relink_on_warm_target
        PASS [   0.318s] (330/331) rune-cli::pins_sync fetch_manifest_at_reads_cargo_toml_through_a_blob_filtered_fetch
        PASS [   4.140s] (331/331) rune-cli bundle::tests::macos_compiles_icon_composer_bundle_with_actool
────────────
     Summary [   4.224s] 331 tests run: 330 passed, 1 failed, 0 skipped
        FAIL [   0.012s] ( 29/331) rune-cli bundle::linux_tests::appimage_config_precedence_and_path_resolution
error: test run failed
##[error]Process completed with exit code 100.
```

</details>

### Linux and Windows tests (`.github/workflows/linux-windows-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/52055191394 — dark (conclusion: `failure`), 2026-12-27 04:12 UTC
- Dark since: 2026-12-17 00:26 UTC (first run of the current streak)
- Job / step: `Linux — Shard 2b (rune-core-suite)` → `Run Shard 2b rune unit and integration tests (lavapipe)`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
        FAIL [   0.194s] (7361/7373) rune::stationary_fold_paint_stability bottom_pinned_nested_growth_fold_text_stays_invariant_at_fractional_scales
        FAIL [   0.190s] (7362/7373) rune::stationary_fold_paint_stability bottom_pinned_reversing_fold_and_empty_body_keep_zero_subpixel_drift
        FAIL [   0.021s] (7363/7373) rune::stationary_fold_paint_stability detached_keep_on_screen_sticky_header_glyphs_stay_invariant_through_settle_and_reopen
        FAIL [   0.183s] (7364/7373) rune::stationary_fold_paint_stability bottom_pinned_vertical_fold_inline_image_keeps_horizontal_and_vertical_snap
        FAIL [   0.017s] (7366/7373) rune::stationary_fold_paint_stability horizontal_scroll_inline_image_glides_subpixel_on_x_and_keeps_y_snapped
        FAIL [   0.162s] (7367/7373) rune::stationary_fold_paint_stability rounded_and_feathered_folds_preserve_interior_without_bleeding_shared_edge
error: test run failed
##[error]Process completed with exit code 100.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rune!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
