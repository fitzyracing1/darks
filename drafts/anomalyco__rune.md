<!-- dark-draft: anomalyco/rune -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/rune

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/rune/issues/new
- **Stars:** 11517 · **Generated:** 2026-12-18T06:41:44.184Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on dev ("macOS tests", "site", "Linux and Windows tests")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### macOS tests (`.github/workflows/macos-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/50237314246 — dark (conclusion: `failure`), 2026-12-18 06:06 UTC
- Dark since: 2026-12-15 18:49 UTC (first run of the current streak)
- Job / step: `macOS — Shard 2 (rune-core-suite)` → `Run unified rune unit, integration, motion stability, and macos_harness tests`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
        FAIL [   0.070s] ( 8497/14382) rune runtime::selection::field_lines::deferred_line_tests::deferred_fractional_dpi_line_bounds_and_first_edit_caret_in_view
        FAIL [   0.070s] ( 8498/14382) rune runtime::selection::field_lines::deferred_line_tests::deferred_input_queries_stay_exact_under_active_shift_table_crlf_and_display_transforms
        FAIL [   0.049s] (10309/14382) rune runtime::web::runtime::mirror_tests::clamped_mirror_repeating_char_replacement_and_ime_cancel_and_copy_then
        FAIL [   0.060s] (10319/14382) rune runtime::web::runtime::tests::clamped_mirror_bounds_large_selection_and_preserves_edit_ime_copy_cut
        FAIL [   0.028s] (12978/14382) rune window::host::events::window::pointer_tests::wayland_button_target_recovers_stationary_press_after_blur_without_reviving_release_hover
        FAIL [   0.025s] (13065/14382) rune window::host::present::lease_tests::drain_does_not_attribute_or_drop_pending_ui_input
error: test run failed
##[error]Process completed with exit code 100.
```

</details>

### site (`.github/workflows/site.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/50093562070 — dark (conclusion: `failure`), 2026-12-17 15:50 UTC
- Dark since: 2026-12-16 22:55 UTC (first run of the current streak)
- Job / step: `deploy` → `Run bun run deploy:dev`
- Likely cause: at new ShellPromise (native:75:16) (native:75)

<details><summary>End of the job log</summary>

```
}
ShellError: Failed with exit code 1
 exitCode: 1,
   stdout: "\u001B[36mvite v8.1.3 \u001B[32mbuilding ssr environment for dev...\u001B[36m\u001B[39m\n\u001B[2K\rtransforming...✓ 5 modules transformed.\nrendering chunks...\ncomputing gzip size...\n.cloudflare/output/v0…
   stderr: "\u001B[31m✗\u001B[39m Build failed in 67ms\n\u001B[31merror during build:\n\u001B[31mBuild failed with 1 error:\n\n[plugin rune-snippets]\nError: snippet \"app-main\": examples/settings/src/main.rs: no line …
      at new ShellPromise (native:75:16)
      at BunShell (native:195:35)
##[error]
```

</details>

### Linux and Windows tests (`.github/workflows/linux-windows-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/50222920636 — dark (conclusion: `failure`), 2026-12-18 04:12 UTC
- Dark since: 2026-12-17 00:26 UTC (first run of the current streak)
- Job / step: `Linux — Shard 3 (kit-and-web-apps)` → `Run rune-kit, rune-headless, rune-mermaid, rune-www, and kit-gallery tests`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
        SLOW [  38.821s] (3499/3805) rune-kit-core markdown::table::window_tests::windowed_gfm_table_append_under_bottom_pinned_growth_all_variants
        FAIL [   0.016s] (  28/3805) rune-headless combobox::tests::combobox_chains_caller_trigger_search_and_option_handlers
        FAIL [   0.033s] ( 504/3805) rune-headless tree::builder_tests::headless_tree_default_and_custom_labels_render_and_typeahead
        FAIL [   0.027s] (1307/3805) rune-kit::markdown markdown_table_card::an_outlined_table_header_rounds_inside_the_outline
        FAIL [   0.085s] (2131/3805) rune-kit-core markdown::block_window_tests::windowed_copy_parses_chunked_streaming_list_endpoints
        FAIL [   0.060s] (2308/3805) rune-kit-core markdown::render::code::tests::table_radius_applies_across_outlined_framed_scroll_wide_hover_and_plan
error: test run failed
##[error]Process completed with exit code 100.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rune!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
