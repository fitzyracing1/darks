<!-- dark-draft: anomalyco/rune -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/rune

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/rune/issues/new
- **Stars:** 11722 · **Generated:** 2026-12-18T12:38:32.097Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on dev ("macOS tests", "Linux and Windows tests")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### macOS tests (`.github/workflows/macos-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/50291727008 — dark (conclusion: `failure`), 2026-12-18 12:06 UTC
- Dark since: 2026-12-15 18:49 UTC (first run of the current streak)
- Job / step: `macOS — Shard 4 (tools-and-matrix)` → `Run CLI, updater, ref, i18n, and psychoscript tests`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
        PASS [   0.209s] (243/245) rune-cli::pins_sync fetch_manifest_at_reads_cargo_toml_through_a_blob_filtered_fetch
        PASS [   0.365s] (244/245) rune-cli::new_and_lockfile upstream_dev_rev_never_pins_fork_or_unpushed_local_commits
        PASS [   3.064s] (245/245) rune-cli bundle::tests::macos_compiles_icon_composer_bundle_with_actool
────────────
     Summary [   3.126s] 245 tests run: 244 passed, 1 failed, 0 skipped
        FAIL [   0.008s] ( 31/245) rune-cli bundle::linux_tests::appimage_config_precedence_and_path_resolution
error: test run failed
##[error]Process completed with exit code 100.
```

</details>

### Linux and Windows tests (`.github/workflows/linux-windows-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/50254912240 — dark (conclusion: `failure`), 2026-12-18 08:14 UTC
- Dark since: 2026-12-17 00:26 UTC (first run of the current streak)
- Job / step: `Windows — Shard 1 (foundation)` → `Run foundation crate tests (WARP)`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
────────────
     Summary [ 284.797s] 7497 tests run: 7494 passed (1 slow), 3 failed, 16 skipped
        SLOW [  43.657s] (4190/7497) rune-media-surface native_surface::gpu_tests::queued_video_frames_then_readback
        FAIL [   0.037s] (2394/7497) rune-image codec_feature_tests::web_browser_feature_gates_manifest_deps_and_js_snippets
        FAIL [   0.104s] (6379/7497) rune-text paragraphs::keying::same_rev_diff_tests::same_rev_pending_direct_edits_reuse_and_match_cold
        FAIL [   0.126s] (6469/7497) rune-text paragraphs::rebreak_defer_extra_tests::owned_rebreak_preserves_shaped_hint_at_threshold_and_when_partially_waiting
error: test run failed
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rune!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
