<!-- dark-draft: anomalyco/rune -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/rune

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/rune/issues/new
- **Stars:** 15729 · **Generated:** 2027-01-02T00:47:09.018Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on dev ("Linux and Windows tests", "macOS tests")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### Linux and Windows tests (`.github/workflows/linux-windows-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/53207200512 — dark (conclusion: `failure`), 2027-01-01 22:09 UTC
- Dark since: 2026-12-17 00:26 UTC (first run of the current streak)
- Job / step: `Linux — Shard 4 (tools-and-matrix)` → `Run motion audit suite`
- Likely cause: zero-reveal.gate.txt

<details><summary>End of the job log</summary>

```
todo-add-remove.gate.txt.rec.json
todo-add-remove.jsonl
wheel-distance-end.json
wheel-distance.gate.txt
wheel-distance.gate.txt.rec.json
wheel-distance.jsonl
zero-reveal.gate.txt
##[error]Process completed with exit code 1.
```

</details>

### macOS tests (`.github/workflows/macos-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/53220912355 — dark (conclusion: `failure`), 2027-01-02 00:09 UTC
- Dark since: 2027-01-02 00:09 UTC (first run of the current streak)
- Job / step: `macOS — Shard 2 (rune-core-suite)` → `Run unified rune unit, integration, motion stability, and macos_harness tests`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
        PASS [   0.011s] (16808/16809) rune::window_host_surface window::surface::win::tests::launcher_stale_reveal_waits_for_an_unsettled_hidden_frame
        PASS [   0.011s] (16809/16809) rune::window_host_surface window::surface::win::tests::on_ready_runs_for_a_window_launched_occluded_or_hidden
────────────
     Summary [ 350.050s] 16809 tests run: 16808 passed (1 slow), 1 failed, 39 skipped
        SLOW [  32.906s] ( 8016/16809) rune::runtime_commit runtime::commit::remount::boundary_parity_tests::fixed_scrollport_inflow_and_pinned_virtual_remounts_match_reference_bit_for_bit
        FAIL [   2.137s] ( 1366/16809) rune::host_app_input text::pixel_compare::tests::macos_smoothing_stays_near_smoothed_coretext
error: test run failed
##[error]Process completed with exit code 100.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rune!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
