<!-- dark-draft: anomalyco/rune -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/rune

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/rune/issues/new
- **Stars:** 13874 · **Generated:** 2026-12-22T12:39:26.553Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on dev ("macOS tests", "Linux and Windows tests", "check")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### macOS tests (`.github/workflows/macos-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/51053080888 — dark (conclusion: `failure`), 2026-12-22 12:05 UTC
- Dark since: 2026-12-15 18:49 UTC (first run of the current streak)
- Job / step: `macOS — Shard 4 (tools-and-matrix)` → `Run CLI, updater, ref, i18n, and psychoscript tests`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
        PASS [   0.461s] (304/306) rune-cli::cli touch_bin_entries_advances_mtime_preserving_bytes_and_forces_cargo_relink_on_warm_target
        PASS [   0.272s] (305/306) rune-cli::pins_sync fetch_manifest_at_reads_cargo_toml_through_a_blob_filtered_fetch
        PASS [   3.200s] (306/306) rune-cli bundle::tests::macos_compiles_icon_composer_bundle_with_actool
────────────
     Summary [   3.289s] 306 tests run: 305 passed, 1 failed, 0 skipped
        FAIL [   0.013s] ( 30/306) rune-cli bundle::linux_tests::appimage_config_precedence_and_path_resolution
error: test run failed
##[error]Process completed with exit code 100.
```

</details>

### Linux and Windows tests (`.github/workflows/linux-windows-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/51030760870 — dark (conclusion: `failure`), 2026-12-22 10:11 UTC
- Dark since: 2026-12-17 00:26 UTC (first run of the current streak)
- Job / step: `Linux — Shard 2a (rune-core-suite)` → `Run Shard 2a rune integration and stability tests (lavapipe)`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
        FAIL [   3.566s] (4756/7679) rune::runtime_tests runtime::tests::thought_sticky::nested_thought_sticky_motion
        FAIL [   0.008s] (6826/7679) rune::window_core window::spec::options::tests::apply_unix_app_id_sets_winit_name_with_window_precedence_and_process_fallback
        FAIL [   0.035s] (7205/7679) rune::window_host_surface window::host::draw::tests::cursor_moved_skips_redraw_within_same_hovered_row_and_keeps_quiet_timer_and_loop_frames
        FAIL [   0.015s] (7249/7679) rune::window_host_surface window::host::events::window::pointer_tests::wayland_button_target_recovers_stationary_press_after_blur_without_reviving_release_hover
     SIGSEGV [   1.336s] (7428/7679) rune::window_host_surface window::host::rest_atlas_reclaim_tests::delegating_empty_effect_registry_hash_only_wake_runs_prepare_ui_once
        FAIL [   0.008s] (7478/7679) rune::window_host_surface window::surface::damage::occlude_tests::collect_suffix_occluders_skips_prefix_scan_when_disjoint_from_dirty_bbox
error: test run failed
##[error]Process completed with exit code 100.
```

</details>

### check (`.github/workflows/check.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/51056646199 — dark (conclusion: `cancelled`), 2026-12-22 12:24 UTC
- Dark since: 2026-12-22 12:24 UTC (first run of the current streak)
- Job / step: `windows-check` → `Check core Windows crates (lib, bins, tests, unified feature set)`
- Likely cause: Canceling since a higher priority waiting request for check-refs/heads/dev exists

<details><summary>End of the job log</summary>

```
warning: variable does not need to be mutable
   --> crates\rune-runtime\src\runtime\input\action\burst.rs:447:9
    |
447 |     let mut guard = BurstEditGuard { edit, saved, token };
    |         ----^^^^^
    |         |
    |         help: remove this `mut`
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rune!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
