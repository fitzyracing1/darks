<!-- dark-draft: anomalyco/rune -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/rune

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/rune/issues/new
- **Stars:** 12906 · **Generated:** 2026-12-20T00:49:26.794Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on dev ("macOS tests", "Linux and Windows tests")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### macOS tests (`.github/workflows/macos-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/50557717733 — dark (conclusion: `failure`), 2026-12-20 00:09 UTC
- Dark since: 2026-12-15 18:49 UTC (first run of the current streak)
- Job / step: `macOS — Shard 3 (kit-and-web-apps)` → `Run rune-kit, rune-headless, rune-mermaid, rune-www, and kit-gallery tests`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
        FAIL [   0.168s] (1985/3975) rune-kit-core controls::switch::tests::focused_switch_in_retained_region_splices_on_click_and_space
        FAIL [   0.076s] (2660/3975) rune-kit-core markdown::wrap_diff_tests::cjk_inline_code_chains_wrap_between_spans_and_keep_find_copy_and_streaming_clean
        FAIL [   0.041s] (3098/3975) rune-kit-core scroll_bar::tests::kept_prepend_projects_thumb_in_the_same_frame_without_retelling_observers
        FAIL [   0.046s] (3377/3975) rune-kit-core sortable::focus_and_return_tests::focusable_sortable_slots_and_lifted_virtual_container_draw_inset_kit_focus_ring
        FAIL [   0.052s] (3482/3975) rune-kit-core swipe_row::tests::touch_full_swipe_emits_single_haptic_and_commits_first_action
        FAIL [   0.042s] (3649/3975) rune-kit-core tree::tests::tree_scroll_bar_renders_drags_wheels_pages_reveals_with_zero_commits
error: test run failed
##[error]Process completed with exit code 100.
```

</details>

### Linux and Windows tests (`.github/workflows/linux-windows-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/50534063057 — dark (conclusion: `failure`), 2026-12-19 20:10 UTC
- Dark since: 2026-12-17 00:26 UTC (first run of the current streak)
- Job / step: `Linux — Shard 1 (foundation)` → `Run foundation crate tests (lavapipe)`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
        PASS [   0.017s] (8212/8212) rune-zstd::rfc8878 round_trip_across_sizes_levels_and_windows
────────────
     Summary [  96.170s] 8212 tests run: 8209 passed, 3 failed, 17 skipped
        FAIL [   0.005s] (  74/8212) rune-a11y linux::adapter_tests::adapter_subtree_tests::fx_backed_selection_coalescing_and_dbus_encoded_maps_preserve_results
        FAIL [   0.005s] (1909/8212) rune-gpu builtin_spv::tests::flat_uber_and_effects_archives_are_word_aligned_sorted_and_valid_spirv
        FAIL [   0.011s] (2639/8212) rune-image codec_feature_tests::web_browser_feature_gates_manifest_deps_and_js_snippets
error: test run failed
##[error]Process completed with exit code 100.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rune!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
