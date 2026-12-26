<!-- dark-draft: anomalyco/rune -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/rune

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/rune/issues/new
- **Stars:** 14721 · **Generated:** 2026-12-26T06:41:59.733Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on dev ("macOS tests", "Linux and Windows tests", "www")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### macOS tests (`.github/workflows/macos-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/51906956984 — dark (conclusion: `failure`), 2026-12-26 06:06 UTC
- Dark since: 2026-12-15 18:49 UTC (first run of the current streak)
- Job / step: `macOS — Shard 4 (tools-and-matrix)` → `Run CLI, updater, ref, i18n, and psychoscript tests`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
        PASS [   0.479s] (313/315) rune-cli::cli touch_bin_entries_advances_mtime_preserving_bytes_and_forces_cargo_relink_on_warm_target
        PASS [   0.294s] (314/315) rune-cli::pins_sync fetch_manifest_at_reads_cargo_toml_through_a_blob_filtered_fetch
        PASS [   3.853s] (315/315) rune-cli bundle::tests::macos_compiles_icon_composer_bundle_with_actool
────────────
     Summary [   3.951s] 315 tests run: 314 passed, 1 failed, 0 skipped
        FAIL [   0.010s] ( 29/315) rune-cli bundle::linux_tests::appimage_config_precedence_and_path_resolution
error: test run failed
##[error]Process completed with exit code 100.
```

</details>

### Linux and Windows tests (`.github/workflows/linux-windows-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/51895104564 — dark (conclusion: `failure`), 2026-12-26 04:12 UTC
- Dark since: 2026-12-17 00:26 UTC (first run of the current streak)
- Job / step: `Windows — Shard 1 (foundation)` → `Run foundation crate tests (WARP)`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
       ABORT [   0.336s] (6618/9396) rune-render-fx layers::tiles::tests::over_budget_tiled_layer_auto_inlines_during_resize_flight_and_promotes_back
           - with code 0xc0000005: Invalid access to memory location. (os error 998)
        FAIL [   0.044s] (7467/9396) rune-text layout::box_decos::tests::span_box_decorations_linear_visits_and_bit_exact_parity_across_ltr_rtl_and_bidi
        FAIL [   0.041s] (7567/9396) rune-text layout::cache::tests::rest_releases_direct_write_faces_and_sources_and_reloads_lazily
        FAIL [   0.092s] (8080/9396) rune-text paragraphs::keying::same_rev_diff_tests::same_rev_pending_direct_edits_reuse_and_match_cold
        FAIL [   0.019s] (8597/9396) rune-text::shaper_hit_alloc mixed_script_variable_font_rtl_hit_performs_zero_per_run_allocations
error: test run failed
##[error]Process completed with exit code 1.
```

</details>

### www (`.github/workflows/www.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/51908104349 — dark (conclusion: `failure`), 2026-12-26 06:17 UTC
- Dark since: 2026-12-24 00:27 UTC (first run of the current streak)
- Job / step: `deploy` → `Deploy`
- Likely cause: ┌ Error

<details><summary>End of the job log</summary>

```
│ Cloudflare Workers supports assets with sizes of up to 25 MiB. We found a file
│ /home/runner/work/rune/rune/www/.cloudflare/output/v0/workers/default/assets/components/app_bg.wasm
│ with a size of 27.8 MiB.
│ Ensure all assets in your assets directory
│ "/home/runner/work/rune/rune/www/.cloudflare/output/v0/workers/default/assets"
│ conform with the Workers maximum size requirement.
└
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rune!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
