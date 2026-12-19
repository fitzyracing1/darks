<!-- dark-draft: anomalyco/rune -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/rune

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/rune/issues/new
- **Stars:** 12681 · **Generated:** 2026-12-19T18:34:09.980Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on dev ("macOS tests", "Linux and Windows tests")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### macOS tests (`.github/workflows/macos-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/50521132671 — dark (conclusion: `failure`), 2026-12-19 18:04 UTC
- Dark since: 2026-12-15 18:49 UTC (first run of the current streak)
- Job / step: `macOS — Shard 4 (tools-and-matrix)` → `Run CLI, updater, ref, i18n, and psychoscript tests`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
        PASS [   0.201s] (247/249) rune-cli::pins_sync fetch_manifest_at_reads_cargo_toml_through_a_blob_filtered_fetch
        PASS [   0.359s] (248/249) rune-cli::new_and_lockfile upstream_dev_rev_never_pins_fork_or_unpushed_local_commits
        PASS [   2.961s] (249/249) rune-cli bundle::tests::macos_compiles_icon_composer_bundle_with_actool
────────────
     Summary [   3.027s] 249 tests run: 248 passed, 1 failed, 0 skipped
        FAIL [   0.008s] ( 29/249) rune-cli bundle::linux_tests::appimage_config_precedence_and_path_resolution
error: test run failed
##[error]Process completed with exit code 100.
```

</details>

### Linux and Windows tests (`.github/workflows/linux-windows-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/50497071112 — dark (conclusion: `failure`), 2026-12-19 14:09 UTC
- Dark since: 2026-12-17 00:26 UTC (first run of the current streak)
- Job / step: `Linux — Shard 1 (foundation)` → `Run foundation crate tests (lavapipe)`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
        PASS [   0.191s] (8201/8201) rune-xkb::abi dlopen_cache_and_live_smoke_if_present
────────────
     Summary [ 103.290s] 8201 tests run: 8198 passed, 3 failed, 17 skipped
        FAIL [   0.005s] (  73/8201) rune-a11y linux::adapter_tests::adapter_subtree_tests::fx_backed_selection_coalescing_and_dbus_encoded_maps_preserve_results
        FAIL [   0.011s] (1906/8201) rune-gpu builtin_spv::tests::flat_uber_and_effects_archives_are_word_aligned_sorted_and_valid_spirv
        FAIL [   0.013s] (2635/8201) rune-image codec_feature_tests::web_browser_feature_gates_manifest_deps_and_js_snippets
error: test run failed
##[error]Process completed with exit code 100.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rune!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
