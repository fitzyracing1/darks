<!-- dark-draft: anomalyco/rune -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/rune

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/rune/issues/new
- **Stars:** 12441 · **Generated:** 2026-12-19T12:35:44.445Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on dev ("macOS tests", "Linux and Windows tests")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### macOS tests (`.github/workflows/macos-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/50485158344 — dark (conclusion: `failure`), 2026-12-19 12:05 UTC
- Dark since: 2026-12-15 18:49 UTC (first run of the current streak)
- Job / step: `macOS — Shard 3 (kit-and-web-apps)` → `Run rune-kit, rune-headless, rune-mermaid, rune-www, and kit-gallery tests`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
        FAIL [   0.015s] (1367/3973) rune-kit::markdown markdown_table_card::an_outlined_table_header_rounds_inside_the_outline
        FAIL [   0.051s] (1740/3973) rune-kit-core containers::table::resize_key_tests::keyboard_resize_pair_flex_uses_current_widths_after_viewport_reflow
        FAIL [   0.156s] (1984/3973) rune-kit-core controls::switch::tests::focused_switch_in_retained_region_splices_on_click_and_space
        FAIL [   0.035s] (3096/3973) rune-kit-core scroll_bar::tests::kept_prepend_projects_thumb_in_the_same_frame_without_retelling_observers
        FAIL [   0.052s] (3481/3973) rune-kit-core swipe_row::tests::touch_full_swipe_emits_single_haptic_and_commits_first_action
        FAIL [   0.038s] (3646/3973) rune-kit-core tree::tests::tree_scroll_bar_renders_drags_wheels_pages_reveals_with_zero_commits
error: test run failed
##[error]Process completed with exit code 100.
```

</details>

### Linux and Windows tests (`.github/workflows/linux-windows-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/50463891191 — dark (conclusion: `failure`), 2026-12-19 08:12 UTC
- Dark since: 2026-12-17 00:26 UTC (first run of the current streak)
- Job / step: `Linux — Shard 4 (tools-and-matrix)` → `Run CLI, updater, ref, i18n, and psychoscript tests`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
        FAIL [   0.013s] (176/247) rune-psychoscript ui::rows::tests::virtual_list_row_versions_rebuilds_only_changed_row
        FAIL [   0.049s] (183/247) rune-psychoscript ui::rows::tests::virtual_list_rejects_invalid_count_estimated_row_height_and_gap
        FAIL [   0.016s] (189/247) rune-psychoscript ui::view::tests::memo_each_and_virtual_list_hit_and_miss_with_array_versions
        FAIL [   0.015s] (191/247) rune-psychoscript ui::view::tests::ui_each_single_vec_preserves_order_and_memoization
        FAIL [   0.013s] (203/247) rune-psychoscript vm::boot_tests::host_setup_obj_set_str_and_custom_getters_work_with_lazy_host_nodes_in_jsx
        FAIL [   0.173s] (225/247) rune-psychoscript ui::view::tests::version_hash_shared_list_budget_strings_and_getter_errors
error: test run failed
##[error]Process completed with exit code 100.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rune!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
