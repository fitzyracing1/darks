<!-- dark-draft: anomalyco/rune -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/rune

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/rune/issues/new
- **Stars:** 14100 · **Generated:** 2026-12-23T06:44:08.805Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on dev ("macOS tests", "Linux and Windows tests", "www")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### macOS tests (`.github/workflows/macos-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/51262544864 — dark (conclusion: `failure`), 2026-12-23 06:07 UTC
- Dark since: 2026-12-15 18:49 UTC (first run of the current streak)
- Job / step: `macOS — Shard 3 (kit-and-web-apps)` → `Run rune-kit, rune-headless, rune-mermaid, rune-www, kit-gallery, rune-fx, rune-knobs, rune-perf-monitor, rune-light, and rune-theme-opencode tests`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
        FAIL [   0.138s] (2889/4708) rune-kit-core markdown::table::window_tests::streaming_800_to_801_append_avoids_doc_clone_and_measures_o1
        FAIL [   0.088s] (2972/4708) rune-kit-core markdown::wrap_diff_tests::cjk_inline_code_chains_wrap_between_spans_and_keep_find_copy_and_streaming_clean
        FAIL [   0.128s] (2998/4708) rune-kit-core media_viewer::tests::mid_gesture_mutations_slot_scoped_erasing_and_escape_wipe_callback_stay_consistent
        FAIL [   0.544s] (3401/4708) rune-kit-core scroll_bar::motion_tests::bars_that_keep_their_springs_draw_the_same_frames
        FAIL [   0.048s] (3409/4708) rune-kit-core scroll_bar::tests::kept_prepend_projects_thumb_in_the_same_frame_without_retelling_observers
        FAIL [   0.045s] (3715/4708) rune-kit-core sortable::focus_and_return_tests::focusable_sortable_slots_and_lifted_virtual_container_draw_inset_kit_focus_ring
error: test run failed
##[error]Process completed with exit code 100.
```

</details>

### Linux and Windows tests (`.github/workflows/linux-windows-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/51244824135 — dark (conclusion: `failure`), 2026-12-23 04:12 UTC
- Dark since: 2026-12-17 00:26 UTC (first run of the current streak)
- Job / step: `Linux — Shard 3 (kit-and-web-apps)` → `Run rune-kit, rune-headless, rune-mermaid, rune-www, kit-gallery, rune-fx, rune-knobs, rune-perf-monitor, rune-light, and rune-theme-opencode tests`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
        FAIL [   0.022s] (2692/4709) rune-kit-core markdown::render::code::overflow::tests::display_math_eof_ordinal_shift_does_not_reuse_overflow_slot
        FAIL [   0.344s] (2892/4709) rune-kit-core markdown::table::window_tests::streaming_800_to_801_append_avoids_doc_clone_and_measures_o1
        FAIL [   0.034s] (2993/4709) rune-kit-core media_viewer::tests::mid_gesture_mutations_slot_scoped_erasing_and_escape_wipe_callback_stay_consistent
        FAIL [   1.370s] (3372/4709) rune-kit-core scroll_bar::motion_tests::bars_that_keep_their_springs_draw_the_same_frames
        FAIL [   0.027s] (3409/4709) rune-kit-core scroll_bar::tests::kept_prepend_projects_thumb_in_the_same_frame_without_retelling_observers
        FAIL [   0.023s] (3711/4709) rune-kit-core sortable::focus_and_return_tests::focusable_sortable_slots_and_lifted_virtual_container_draw_inset_kit_focus_ring
error: test run failed
##[error]Process completed with exit code 100.
```

</details>

### www (`.github/workflows/www.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/51264566459 — dark (conclusion: `failure`), 2026-12-23 06:19 UTC
- Dark since: 2026-12-23 00:27 UTC (first run of the current streak)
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
