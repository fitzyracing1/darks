<!-- dark-draft: anomalyco/rune -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/rune

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/rune/issues/new
- **Stars:** 9428 · **Generated:** 2026-12-04T01:34:28.574Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Skipped: upstream already tracking

- android (`.github/workflows/android.yml`): [issue #3015](https://github.com/anomalyco/rune/issues/3015) "Web (Android, WebGL2): text inside card elements renders with missing glyphs", [issue #3229](https://github.com/anomalyco/rune/issues/3229) "Android RuneView: a pinned/centred modal scrim does not lay out a child column", [issue #110](https://github.com/anomalyco/rune/issues/110) "iOS and Android: an app built on Rune can pass an independent WCAG 2.1 A and AA audit"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: 4 workflows dark on dev ("Linux and Windows tests", "www", "clippy", +1 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### Linux and Windows tests (`.github/workflows/linux-windows-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/47178465858 — dark (conclusion: `cancelled`), 2026-12-03 18:51 UTC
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
test window::tests::updates_that_change_nothing_do_not_delay_due_timers ... ok
test window::tests::a_frame_that_draws_the_same_pixels_is_the_same ... ok
##[error]The operation was canceled.
```

</details>

### www (`.github/workflows/www.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/47243450791 — dark (conclusion: `cancelled`), 2026-12-04 01:26 UTC
- Dark since: 2026-12-04 00:21 UTC (first run of the current streak)
- Likely cause: run cancelled

### clippy (`.github/workflows/clippy.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/47243450632 — dark (conclusion: `cancelled`), 2026-12-04 01:26 UTC
- Dark since: 2026-12-04 01:26 UTC (first run of the current streak)
- Likely cause: run cancelled

### check (`.github/workflows/check.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/47243450578 — dark (conclusion: `cancelled`), 2026-12-04 01:26 UTC
- Dark since: 2026-12-04 01:26 UTC (first run of the current streak)
- Likely cause: run cancelled

If this is already known or expected, feel free to close. Thanks for maintaining rune!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
