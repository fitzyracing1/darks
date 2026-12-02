<!-- dark-draft: anomalyco/rune -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/rune

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/rune/issues/new
- **Stars:** 9287 · **Generated:** 2026-12-02T12:54:34.382Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on dev ("site", "Linux and Windows tests", "macOS tests")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### site (`.github/workflows/site.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/46811552888 — dark (conclusion: `failure`), 2026-12-02 04:40 UTC
- Dark since: 2026-12-02 01:48 UTC (first run of the current streak)
- Job / step: `deploy` → `Run bun run deploy:dev`
- Likely cause: at new ShellPromise (native:75:16) (native:75)

<details><summary>End of the job log</summary>

```
}
ShellError: Failed with exit code 1
 exitCode: 1,
   stdout: "\u001B[36mvite v8.1.3 \u001B[32mbuilding ssr environment for dev...\u001B[36m\u001B[39m\n\u001B[2K\rtransforming...✓ 5 modules transformed.\nrendering chunks...\ncomputing gzip size...\n.cloudflare/output/v0…
   stderr: "\u001B[31m✗\u001B[39m Build failed in 106ms\n\u001B[31merror during build:\n\u001B[31mBuild failed with 1 error:\n\n[plugin rune-snippets]\nError: snippet \"toggle\": examples/settings/src/main.rs: no line s…
      at new ShellPromise (native:75:16)
      at BunShell (native:195:35)
##[error]
```

</details>

### Linux and Windows tests (`.github/workflows/linux-windows-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/46829295205 — dark (conclusion: `failure`), 2026-12-02 07:01 UTC
- Dark since: 2026-12-02 07:01 UTC (first run of the current streak)
- Job / step: `linux-tests` → `Run unit test suites (lavapipe)`
- Likely cause: The job has exceeded the maximum execution time of 1h30m0s

<details><summary>End of the job log</summary>

```
test window::wayland_wake::tests::window_with_no_layer_overlay_never_sets_wake_flag_or_wakes ... ok
test window::wm_state::tests::app_that_never_reads_wm_state_does_no_extra_work_when_wm_state_changes ... ok
test window::wm_state::tests::bits_stays_within_17_bits_and_distinguishes_every_state_transition ... ok
test window::wm_state::tests::tiled_edges_helpers_report_any_and_empty ... ok
test window::wm_state::tests::wm_state_rebuilds_reading_view_and_memos_only_on_change_and_clears_for_staged_subviews ... ok
test window::tests::a_frame_that_draws_the_same_pixels_is_the_same ... ok
test window::retire::tests::give_back_all_returns_while_gpu_work_is_in_flight_and_retires_it_on_later_turns ... ok
##[error]The operation was canceled.
```

</details>

### macOS tests (`.github/workflows/macos-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/46829335769 — dark (conclusion: `failure`), 2026-12-02 07:01 UTC
- Dark since: 2026-12-02 07:01 UTC (first run of the current streak)
- Job / step: `test` → `Run cargo test -p rune -p rune-core -p rune-edit -p rune-gpu -p rune-image -p rune-media -p rune-spell -p rune-text -p rune-mermaid -p rune-kit --features rune/test-gpu-counters,rune-gpu/test-gpu-counters,rune-kit/markdown,rune-kit/mermaid --no-fail-fast`
- Likely cause: error: 1 target failed:

<details><summary>End of the job log</summary>

```
test crates/rune-text/src/positioned.rs - positioned::PositionedText::view_box (line 299) ... ok
test crates/rune-text/src/fonts/system_fonts/installed.rs - fonts::system_fonts::installed::installed_families (line 55) ... ok
test crates/rune-text/src/fonts/system_fonts/installed.rs - fonts::system_fonts::installed::InstalledFamily (line 14) ... ok
test result: ok. 26 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.03s
all doctests ran in 0.37s; merged doctests compilation took 0.34s
error: 1 target failed:
    `-p rune-image --lib`
##[error]Process completed with exit code 101.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rune!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
