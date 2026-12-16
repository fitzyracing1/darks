<!-- dark-draft: anomalyco/rune -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/rune

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/rune/issues/new
- **Stars:** 10827 · **Generated:** 2026-12-16T06:40:59.346Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on dev ("Linux and Windows tests", "macOS tests")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### Linux and Windows tests (`.github/workflows/linux-windows-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/49716337842 — dark (conclusion: `failure`), 2026-12-16 04:12 UTC
- Dark since: 2026-12-15 18:48 UTC (first run of the current streak)
- Job / step: `Windows — Shard 1 (foundation)` → `Run foundation crate tests (WARP)`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
        FAIL [   0.038s] (4929/5431) rune-text paragraphs::settled_cost_tests::settled_splice_ime_preedit_and_commit_large_doc_zero_scans
        FAIL [   0.037s] (4936/5431) rune-text paragraphs::settled_ime_tests::settled_direct_layout_ime_preedit_lifecycle_preserves_shaped_paragraphs_without_content_copy
        FAIL [   0.028s] (4937/5431) rune-text paragraphs::settled_ime_tests::settled_reconversion_multiline_selection_crlf_bidi_and_layout_spans_parity
        FAIL [   0.009s] (5173/5431) rune-theme-opencode provider_icons::tests::full_catalog_deduplicates_shared_bodies_and_exports_valid_json
        FAIL [   0.043s] (5421/5431) rune-window win32::wndproc_tests::wm_paint_while_buffering_validates_without_rearming_until_handler_exits
     TIMEOUT [  73.160s] (5431/5431) rune-taffy store::tests::snapshot_and_splice_parked_slot_preserves_oof_free_cold_final_and_clears_with_oof
error: test run failed
##[error]Process completed with exit code 1.
```

</details>

### macOS tests (`.github/workflows/macos-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/49731960369 — dark (conclusion: `failure`), 2026-12-16 06:06 UTC
- Dark since: 2026-12-15 18:49 UTC (first run of the current streak)
- Job / step: `macOS — Shard 4 (tools-and-matrix)` → `Run CLI, updater, ref, i18n, and psychoscript tests`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
        PASS [   3.209s] (201/201) rune-cli bundle::tests::macos_compiles_icon_composer_bundle_with_actool
────────────
     Summary [   3.262s] 201 tests run: 198 passed, 3 failed, 0 skipped
        FAIL [   0.008s] (  4/201) rune-cli android::compact_tests::config_resolves_compact_flags_and_proguard_rules_precedence
        FAIL [   0.008s] (  8/201) rune-cli android::compact_tests::r8_args_aapt2_proguard_metadata_and_d8_fallback
        FAIL [   0.007s] (165/201) rune-cli::cli rune_new_scaffolds_valid_pinned_project_and_passes_pin_checks
error: test run failed
##[error]Process completed with exit code 100.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rune!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
