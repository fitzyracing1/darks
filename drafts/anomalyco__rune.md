<!-- dark-draft: anomalyco/rune -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/rune

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/rune/issues/new
- **Stars:** 11320 · **Generated:** 2026-12-18T00:47:50.478Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on dev ("macOS tests", "site", "Linux and Windows tests")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### macOS tests (`.github/workflows/macos-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/50189866488 — dark (conclusion: `failure`), 2026-12-18 00:10 UTC
- Dark since: 2026-12-15 18:49 UTC (first run of the current streak)
- Job / step: `macOS — Shard 2 (rune-core-suite)` → `Run unified rune unit, integration, motion stability, and macos_harness tests`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
        FAIL [   0.058s] ( 3518/14265) rune platform::web_math::present::text_fill_skip_tests::frame_cap_paces_skipped_text_fill_and_preserves_rest_past_two_point_five_seconds
        FAIL [   0.080s] ( 7206/14265) rune runtime::paint::keep::layout_shift_tests::virtual_growth_resize_layout_shift_and_offscreen_overscan_strict_parity
        FAIL [   0.077s] ( 7291/14265) rune runtime::paint::keep::shift::fling_virtual_tests::shifted_sibling_coalescing_absorbs_mounted_rows_and_bounds_inh_cold_before_and_after_rebase
        FAIL [   0.093s] ( 7364/14265) rune runtime::paint::keep::shift::virtual_tests::virtual_rows_fractional_scales_shift_copy_with_nonzero_origin_and_match_fresh
        FAIL [   0.059s] ( 7365/14265) rune runtime::paint::keep::shift::virtual_tests::virtual_rows_hits_unsnapped_and_rounded_borders_at_fractional_scales
        FAIL [   0.042s] (12868/14265) rune window::host::events::window::pointer_tests::wayland_button_target_recovers_stationary_press_after_blur_without_reviving_release_hover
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

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/50169547108 — dark (conclusion: `cancelled`), 2026-12-17 22:08 UTC
- Dark since: 2026-12-17 00:26 UTC (first run of the current streak)
- Likely cause: run cancelled

If this is already known or expected, feel free to close. Thanks for maintaining rune!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
