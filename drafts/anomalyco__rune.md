<!-- dark-draft: anomalyco/rune -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/rune

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/rune/issues/new
- **Stars:** 9346 · **Generated:** 2026-12-03T01:11:12.118Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on dev ("Linux and Windows tests", "www")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### Linux and Windows tests (`.github/workflows/linux-windows-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/46944843831 — dark (conclusion: `failure`), 2026-12-02 18:52 UTC
- Dark since: 2026-12-02 07:01 UTC (first run of the current streak)
- Job / step: `linux-tests` → `Run unit test suites (lavapipe)`
- Likely cause: The job has exceeded the maximum execution time of 1h30m0s

<details><summary>End of the job log</summary>

```
test window::wayland_wake::tests::pending_event_wakes_loop_once_coalesces_while_in_flight_and_returns_to_idle ... ok
test window::wayland_wake::tests::window_with_no_layer_overlay_never_sets_wake_flag_or_wakes ... ok
test window::wm_state::tests::bits_stays_within_17_bits_and_distinguishes_every_state_transition ... ok
test window::wm_state::tests::tiled_edges_helpers_report_any_and_empty ... ok
test window::wm_state::tests::app_that_never_reads_wm_state_does_no_extra_work_when_wm_state_changes ... ok
test window::wm_state::tests::wm_state_rebuilds_reading_view_and_memos_only_on_change_and_clears_for_staged_subviews ... ok
test window::retire::tests::give_back_all_returns_while_gpu_work_is_in_flight_and_retires_it_on_later_turns ... ok
##[error]The operation was canceled.
```

</details>

### www (`.github/workflows/www.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/47007048962 — dark (conclusion: `cancelled`), 2026-12-03 00:54 UTC
- Dark since: 2026-12-03 00:54 UTC (first run of the current streak)
- Job / step: `build` → `Run actions/checkout@v5`
- Likely cause: Canceling since a higher priority waiting request for www-dev exists

<details><summary>End of the job log</summary>

```
hint: Names commonly chosen instead of 'master' are 'main', 'trunk' and
hint: 'development'. The just-created branch can be renamed via this command:
hint:
hint: 	git branch -m <name>
hint:
hint: Disable this message with "git config set advice.defaultBranchName false"
Initialized empty Git repository in /home/runner/work/rune/rune/.git/
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rune!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
