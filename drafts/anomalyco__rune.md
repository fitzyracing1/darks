<!-- dark-draft: anomalyco/rune -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/rune

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/rune/issues/new
- **Stars:** 15649 · **Generated:** 2027-01-01T06:43:25.223Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on dev ("Linux and Windows tests", "macOS tests")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### Linux and Windows tests (`.github/workflows/linux-windows-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/53086904171 — dark (conclusion: `failure`), 2027-01-01 04:13 UTC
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

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/53098471987 — dark (conclusion: `failure`), 2027-01-01 06:07 UTC
- Dark since: 2027-01-01 06:07 UTC (first run of the current streak)
- Job / step: `macOS — Shard 2 (rune-core-suite)` → `Run unified rune unit, integration, motion stability, and macos_harness tests`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
        PASS [   0.006s] (16712/16712) rune::window_host_surface window::surface::win::tests::on_ready_runs_for_a_window_launched_occluded_or_hidden
────────────
     Summary [ 334.062s] 16712 tests run: 16711 passed (2 slow), 1 failed, 39 skipped
        SLOW [  36.758s] ( 7910/16712) rune::runtime_commit runtime::commit::remount::boundary_parity_tests::fixed_scrollport_inflow_and_pinned_virtual_remounts_match_reference_bit_for_bit
        SLOW [  60.105s] (11537/16712) rune::runtime_paint runtime::paint::keep::shift::fling_virtual_tests::virtual_rows_5001_fling_preserves_origin_steps_zero_ulp_and_zero_alloc_across_scales
        FAIL [   0.433s] (11088/16712) rune::runtime_tests runtime::tests::one_snap::concentric_icon_shape_and_fill_glide_together_during_motion
error: test run failed
##[error]Process completed with exit code 100.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rune!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
