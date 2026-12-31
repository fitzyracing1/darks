<!-- dark-draft: anomalyco/rune -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/rune

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/rune/issues/new
- **Stars:** 15595 · **Generated:** 2026-12-31T18:36:31.521Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Linux and Windows tests" workflow failing on dev since 2026-12-17
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Linux and Windows tests** workflow (`.github/workflows/linux-windows-tests.yml`) on `dev` has been failing since 2026-12-17. Here is what I saw, in case it's useful:

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/52979271173 — dark (conclusion: `failure`), 2026-12-31 14:11 UTC
- Dark since: 2026-12-17 00:26 UTC (first run of the current streak)
- Job / step: `Windows — Shard 2b (rune-core-suite)` → `Run Shard 2b rune integration and stability tests (WARP)`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
        FAIL [   0.035s] (3290/5562) rune::shell_desktop native_view::windows::tests::non_modal_overlay_cuts_out_clip_hwnd_region_and_restores_on_close
     TIMEOUT [  60.017s] (4167/5562) rune::shell_desktop native_view::windows::tests::cross_process_hung_child_hwnd_resize_does_not_block_ui_thread
        FAIL [   2.654s] (4270/5562) rune::tooling_devtools tooling::headless::inspect::tests::e2e_gpu::headless_gpu_inspect_socket_app_handle_wake_polls_visible_and_hidden
        FAIL [   2.809s] (4283/5562) rune::tooling_devtools tooling::headless::inspect::tests::e2e_gpu::headless_gpu_inspect_socket_multi_window_and_duration_exit
        FAIL [   2.707s] (4285/5562) rune::tooling_devtools tooling::headless::inspect::tests::e2e_gpu::headless_gpu_inspect_socket_setup_waker_polls_visible_and_hidden
        FAIL [  10.817s] (5502/5562) rune::window_core window::win32::resize_sync::entry_tests::idle_compositor_reuses_capacited_drag_ring_and_switches_exact_when_active
error: test run failed
##[error]Process completed with exit code 100.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rune!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
