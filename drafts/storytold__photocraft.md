<!-- dark-draft: storytold/photocraft -->
<!-- draft-state: ready -->
# Upstream issue draft: storytold/photocraft

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/storytold/photocraft/issues/new
- **Stars:** 84422 · **Generated:** 2026-12-14T07:03:35.058Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("FreeBSD", "Perf (nightly)", "SonarCloud")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### FreeBSD (`.github/workflows/freebsd.yml`)

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/49199194772 — dark (conclusion: `failure`), 2026-12-14 02:33 UTC
- Dark since: 2026-12-05 02:26 UTC (first run of the current streak)
- Job / step: `freebsd / FreeBSD 15 x86_64 (build + test)` → `Build and test`
- Likely cause: The hosted runner lost communication with the server. Anything in your workflow that terminates the runner process, starves it for CPU/Memory, or blocks its network access can cause this error.

<details><summary>End of the job log</summary>

```
test dialogs::file_ui::tests::print_dialog_does_not_inherit_scripted_send_override ... ok
test dialogs::file_ui::tests::an_empty_fresh_printer_list_drops_the_saved_driver_settings ... ok
test dialogs::file_ui::print_units_tests::points_and_picas_show_the_measured_values ... ok
test dialogs::file_ui::tests::print_dialog_opens_with_the_settings_remembered_from_an_earlier_session ... ok
test dialogs::file_ui::tests::print_dialog_keeps_saved_settings_when_the_cached_printer_list_is_empty ... ok
test dialogs::file_ui::tests::print_drag_rejects_nonfinite_input_and_bounds_offsets ... ok
test dialogs::file_ui::tests::print_drag_uses_the_resolved_layout_and_travel_in_paper_points_without_accumulation ... ok
test dialogs::file_ui::tests::printer_menu_lists_the_spooler_printers_after_the_default ... ok
```

</details>

### Perf (nightly) (`.github/workflows/perf-nightly.yml`)

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/49206646503 — dark (conclusion: `cancelled`), 2026-12-14 03:37 UTC
- Dark since: 2026-12-05 03:29 UTC (first run of the current streak)
- Job / step: `perf (macOS, Apple GPU)` → `Run benchmarks`
- Likely cause: The job has exceeded the maximum execution time of 2h0m0s

<details><summary>End of the job log</summary>

```
   Compiling open v5.4.5
   Compiling memory-stats v1.2.0
   Compiling photocraft-testkit v0.24.6 (/Users/runner/work/photocraft/photocraft/crates/testkit)
   Compiling photocraft-engine-paint v0.24.6 (/Users/runner/work/photocraft/photocraft/crates/engine-paint)
   Compiling photocraft-engine-vector v0.24.6 (/Users/runner/work/photocraft/photocraft/crates/engine-vector)
   Compiling photocraft-engine v0.24.6 (/Users/runner/work/photocraft/photocraft/crates/engine)
   Compiling egui_kittest v0.37.0 (https://github.com/storytold/egui.git?rev=dab3e05b3ee4636814834c5d846e12ebcf133dc6#dab3e05b)
##[error]The operation was canceled.
```

</details>

### SonarCloud (`.github/workflows/sonarcloud.yml`)

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/49213544589 — dark (conclusion: `failure`), 2026-12-14 04:37 UTC
- Dark since: 2026-12-14 04:37 UTC (first run of the current streak)
- Job / step: `sonarcloud / SonarCloud Scan` → `Fail on Rust shard test failures`
- Likely cause: Coverage shard 3 tests failed (exit 100)

<details><summary>End of the job log</summary>

```
06:02:36.574 INFO  ------------- Upload SCA dependency files
06:02:38.118 INFO  Successfully sent architecture data
06:02:39.981 INFO  Sensor cache published successfully
06:02:43.308 INFO  Analysis total time: 5:14.886 min
06:02:43.310 INFO  SonarScanner Engine completed successfully
06:02:43.401 INFO  EXECUTION SUCCESS
06:02:43.402 INFO  Total time: 5:20.820s
##[error]Coverage shard 3 tests failed (exit 100)
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining photocraft!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
