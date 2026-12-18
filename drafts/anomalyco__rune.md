<!-- dark-draft: anomalyco/rune -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/rune

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/rune/issues/new
- **Stars:** 12028 · **Generated:** 2026-12-18T18:36:04.820Z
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

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/50356647677 — dark (conclusion: `failure`), 2026-12-18 18:06 UTC
- Dark since: 2026-12-15 18:49 UTC (first run of the current streak)
- Job / step: `macOS — Shard 4 (tools-and-matrix)` → `Run CLI, updater, ref, i18n, and psychoscript tests`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
        PASS [   0.203s] (243/245) rune-cli::pins_sync fetch_manifest_at_reads_cargo_toml_through_a_blob_filtered_fetch
        PASS [   0.354s] (244/245) rune-cli::new_and_lockfile upstream_dev_rev_never_pins_fork_or_unpushed_local_commits
        PASS [   2.906s] (245/245) rune-cli bundle::tests::macos_compiles_icon_composer_bundle_with_actool
────────────
     Summary [   2.965s] 245 tests run: 244 passed, 1 failed, 0 skipped
        FAIL [   0.007s] ( 29/245) rune-cli bundle::linux_tests::appimage_config_precedence_and_path_resolution
error: test run failed
##[error]Process completed with exit code 100.
```

</details>

### Linux and Windows tests (`.github/workflows/linux-windows-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/50312372631 — dark (conclusion: `failure`), 2026-12-18 14:10 UTC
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
