<!-- dark-draft: anomalyco/rune -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/rune

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/rune/issues/new
- **Stars:** 13446 · **Generated:** 2026-12-21T06:50:21.259Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on dev ("macOS tests", "Linux and Windows tests", "www")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### macOS tests (`.github/workflows/macos-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/50740701447 — dark (conclusion: `failure`), 2026-12-21 06:09 UTC
- Dark since: 2026-12-15 18:49 UTC (first run of the current streak)
- Job / step: `macOS — Shard 4 (tools-and-matrix)` → `Run CLI, updater, ref, i18n, and psychoscript tests`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
        PASS [   0.344s] (277/279) rune-cli::cli touch_bin_entries_advances_mtime_preserving_bytes_and_forces_cargo_relink_on_warm_target
        PASS [   0.386s] (278/279) rune-cli::new_and_lockfile upstream_dev_rev_never_pins_fork_or_unpushed_local_commits
        PASS [   3.044s] (279/279) rune-cli bundle::tests::macos_compiles_icon_composer_bundle_with_actool
────────────
     Summary [   3.124s] 279 tests run: 278 passed, 1 failed, 0 skipped
        FAIL [   0.011s] ( 30/279) rune-cli bundle::linux_tests::appimage_config_precedence_and_path_resolution
error: test run failed
##[error]Process completed with exit code 100.
```

</details>

### Linux and Windows tests (`.github/workflows/linux-windows-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/50726581752 — dark (conclusion: `failure`), 2026-12-21 04:14 UTC
- Dark since: 2026-12-17 00:26 UTC (first run of the current streak)
- Job / step: `Linux — Shard 1 (foundation)` → `Run foundation crate tests (lavapipe)`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
────────────
     Summary [  96.927s] 8244 tests run: 8240 passed, 4 failed, 16 skipped
        FAIL [   0.006s] (1895/8244) rune-gpu builtin_spv::tests::flat_uber_and_effects_archives_are_word_aligned_sorted_and_valid_spirv
        FAIL [   0.014s] (2657/8244) rune-image codec_feature_tests::web_browser_feature_gates_manifest_deps_and_js_snippets
        FAIL [   0.035s] (6520/8244) rune-text layout::box_decos::tests::span_box_decorations_linear_visits_and_bit_exact_parity_across_ltr_rtl_and_bidi
        FAIL [   0.012s] (7565/8244) rune-text::shaper_hit_alloc mixed_script_variable_font_rtl_hit_performs_zero_per_run_allocations
error: test run failed
##[error]Process completed with exit code 100.
```

</details>

### www (`.github/workflows/www.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/50742846777 — dark (conclusion: `failure`), 2026-12-21 06:25 UTC
- Dark since: 2026-12-21 06:25 UTC (first run of the current streak)
- Job / step: `deploy` → `Deploy`
- Likely cause: ┌ Error

<details><summary>End of the job log</summary>

```
│ Cloudflare Workers supports assets with sizes of up to 25 MiB. We found a file
│ /home/runner/work/rune/rune/www/.cloudflare/output/v0/workers/default/assets/components/app_bg.wasm
│ with a size of 28.8 MiB.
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
