<!-- dark-draft: anomalyco/rune -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/rune

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/rune/issues/new
- **Stars:** 12144 · **Generated:** 2026-12-19T00:47:18.152Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on dev ("macOS tests", "Linux and Windows tests")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### macOS tests (`.github/workflows/macos-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/50415931963 — dark (conclusion: `failure`), 2026-12-19 00:09 UTC
- Dark since: 2026-12-15 18:49 UTC (first run of the current streak)
- Job / step: `macOS — Shard 4 (tools-and-matrix)` → `Run CLI, updater, ref, i18n, and psychoscript tests`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
        PASS [   0.270s] (243/245) rune-cli::pins_sync fetch_manifest_at_reads_cargo_toml_through_a_blob_filtered_fetch
        PASS [   0.473s] (244/245) rune-cli::new_and_lockfile upstream_dev_rev_never_pins_fork_or_unpushed_local_commits
        PASS [   3.565s] (245/245) rune-cli bundle::tests::macos_compiles_icon_composer_bundle_with_actool
────────────
     Summary [   3.633s] 245 tests run: 244 passed, 1 failed, 0 skipped
        FAIL [   0.007s] ( 29/245) rune-cli bundle::linux_tests::appimage_config_precedence_and_path_resolution
error: test run failed
##[error]Process completed with exit code 100.
```

</details>

### Linux and Windows tests (`.github/workflows/linux-windows-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/50398696676 — dark (conclusion: `failure`), 2026-12-18 22:08 UTC
- Dark since: 2026-12-17 00:26 UTC (first run of the current streak)
- Job / step: `Linux — Shard 3 (kit-and-web-apps)` → `Run rune-kit, rune-headless, rune-mermaid, rune-www, and kit-gallery tests`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
        FAIL [   0.052s] (1388/3936) rune-kit::mermaid markdown_fixture::narrow_light
        FAIL [   0.061s] (1391/3936) rune-kit::mermaid markdown_fixture::session_dark
        FAIL [   0.058s] (1392/3936) rune-kit::mermaid markdown_fixture::session_light
        FAIL [   0.029s] (1730/3936) rune-kit-core containers::table::resize_key_tests::keyboard_resize_pair_flex_uses_current_widths_after_viewport_reflow
        FAIL [   0.053s] (2408/3936) rune-kit-core markdown::render::code::tests::table_radius_applies_across_outlined_framed_scroll_wide_hover_and_plan
        FAIL [   0.020s] (3064/3936) rune-kit-core scroll_bar::tests::kept_prepend_projects_thumb_in_the_same_frame_without_retelling_observers
error: test run failed
##[error]Process completed with exit code 100.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rune!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
