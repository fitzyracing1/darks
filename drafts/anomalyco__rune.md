<!-- dark-draft: anomalyco/rune -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/rune

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/rune/issues/new
- **Stars:** 14304 · **Generated:** 2026-12-24T06:43:42.451Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on dev ("macOS tests", "Linux and Windows tests", "www")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### macOS tests (`.github/workflows/macos-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/51523576175 — dark (conclusion: `failure`), 2026-12-24 06:06 UTC
- Dark since: 2026-12-15 18:49 UTC (first run of the current streak)
- Job / step: `macOS — Shard 3 (kit-and-web-apps)` → `Run rune-kit, rune-headless, rune-mermaid, rune-www, kit-gallery, rune-fx, rune-knobs, rune-perf-monitor, rune-light, and rune-theme-opencode tests`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
        FAIL [   0.147s] (2889/4712) rune-kit-core markdown::table::window_tests::streaming_800_to_801_append_avoids_doc_clone_and_measures_o1
        FAIL [   0.079s] (2975/4712) rune-kit-core markdown::wrap_diff_tests::cjk_inline_code_chains_wrap_between_spans_and_keep_find_copy_and_streaming_clean
        FAIL [   0.133s] (3000/4712) rune-kit-core media_viewer::tests::mid_gesture_mutations_slot_scoped_erasing_and_escape_wipe_callback_stay_consistent
        FAIL [   0.667s] (3405/4712) rune-kit-core scroll_bar::motion_tests::bars_that_keep_their_springs_draw_the_same_frames
        FAIL [   0.060s] (3413/4712) rune-kit-core scroll_bar::tests::kept_prepend_projects_thumb_in_the_same_frame_without_retelling_observers
        FAIL [   0.045s] (3718/4712) rune-kit-core sortable::focus_and_return_tests::focusable_sortable_slots_and_lifted_virtual_container_draw_inset_kit_focus_ring
error: test run failed
##[error]Process completed with exit code 100.
```

</details>

### Linux and Windows tests (`.github/workflows/linux-windows-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/51507120238 — dark (conclusion: `failure`), 2026-12-24 04:13 UTC
- Dark since: 2026-12-17 00:26 UTC (first run of the current streak)
- Job / step: `Linux — Shard 4 (tools-and-matrix)` → `Run CLI, updater, ref, i18n, and psychoscript tests`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
        PASS [   0.296s] (283/283) rune-psychoscript watch::tests::watch_debounces_multi_file_ts_saves_into_single_reload
────────────
     Summary [   2.778s] 283 tests run: 280 passed, 3 failed, 0 skipped
        FAIL [   0.018s] ( 67/283) rune-psychoscript signal::tests::host_signal_fire_skips_quiet_signals_and_tracks_connect_once_and_wait
        FAIL [   0.015s] (100/283) rune-psychoscript transform::jsx::hoist_tests::jsx_numeric_text_children_match_js_string_verbatim
        FAIL [   0.022s] (185/283) rune-psychoscript ui::props::tests::percentage_sizes_equal_columns_and_aspect_ratio_layout
error: test run failed
##[error]Process completed with exit code 100.
```

</details>

### www (`.github/workflows/www.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/51507117578 — dark (conclusion: `failure`), 2026-12-24 04:13 UTC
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
