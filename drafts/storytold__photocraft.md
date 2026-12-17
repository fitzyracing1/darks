<!-- dark-draft: storytold/photocraft -->
<!-- draft-state: ready -->
# Upstream issue draft: storytold/photocraft

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/storytold/photocraft/issues/new
- **Stars:** 84845 · **Generated:** 2026-12-17T06:42:03.659Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 4 workflows dark on main ("FreeBSD", "Perf (nightly)", "CI", +1 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### FreeBSD (`.github/workflows/freebsd.yml`)

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/49959083217 — dark (conclusion: `failure`), 2026-12-17 02:25 UTC
- Dark since: 2026-12-05 02:26 UTC (first run of the current streak)
- Job / step: `freebsd / FreeBSD 15 x86_64 (build + test)` → `Build and test`
- Likely cause: The action has timed out.

<details><summary>End of the job log</summary>

```
    dialogs::droplet_ok_validation_tests::stop_for_errors_needs_no_log_file
    menus::perspective_crop_menu_states_tests::a_complete_quad_gates_file_and_window_actions_until_cleared
    tools::type_tool::font_picker_first_style_tests::a_style_row_under_the_chevron_still_applies_that_style
    tools::type_tool::font_picker_recent_tests::a_search_hides_the_recent_section
    tools::type_tool::font_picker_recent_tests::picks_by_click_right_click_and_enter_head_the_reopened_list_newest_first
test result: FAILED. 11497 passed; 8 failed; 5 ignored; 0 measured; 0 filtered out; finished in 1837.90s
error: test failed, to rerun pass `-p photocraft-ui-egui --lib`
##[error]Process completed with exit code 101.
```

</details>

### Perf (nightly) (`.github/workflows/perf-nightly.yml`)

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/49967746707 — dark (conclusion: `cancelled`), 2026-12-17 03:27 UTC
- Dark since: 2026-12-05 03:29 UTC (first run of the current streak)
- Job / step: `perf (macOS, Apple GPU)` → `Run benchmarks`
- Likely cause: The job has exceeded the maximum execution time of 2h0m0s

<details><summary>End of the job log</summary>

```
   Compiling photocraft-engine-vector v0.24.6 (/Users/runner/work/photocraft/photocraft/crates/engine-vector)
   Compiling photocraft-engine v0.24.6 (/Users/runner/work/photocraft/photocraft/crates/engine)
   Compiling open v5.4.5
   Compiling memory-stats v1.2.0
   Compiling photocraft-testkit v0.24.6 (/Users/runner/work/photocraft/photocraft/crates/testkit)
   Compiling egui_kittest v0.37.0 (https://github.com/storytold/egui.git?rev=2bb73d8a200c75634e547460124e6ed1b280547f#2bb73d8a)
   Compiling wat v1.263.0
##[error]The operation was canceled.
```

</details>

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/49966141202 — dark (conclusion: `failure`), 2026-12-17 03:15 UTC
- Dark since: 2026-12-16 11:46 UTC (first run of the current streak)
- Job / step: `gate / lint (artcraft-k8s-main)` → `Gate`
- Likely cause: ModuleNotFoundError: No module named 'yaml'

<details><summary>End of the job log</summary>

```
----------------------------------------------------------------------
Ran 28 tests in 0.100s
OK
Traceback (most recent call last):
  File "/home/runner/_work/photocraft/photocraft/scripts/test-ci-draft-fast-path.py", line 13, in <module>
    import yaml
ModuleNotFoundError: No module named 'yaml'
##[error]Process completed with exit code 1.
```

</details>

### SonarCloud (`.github/workflows/sonarcloud.yml`)

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/49938632834 — dark (conclusion: `failure`), 2026-12-17 00:09 UTC
- Dark since: 2026-12-16 23:01 UTC (first run of the current streak)
- Job / step: `sonarcloud / SonarCloud Scan` → `Fail on Rust shard test failures`
- Likely cause: Coverage shard 4 tests failed (exit 100)

<details><summary>End of the job log</summary>

```
01:25:41.158 INFO  ------------- Upload SCA dependency files
01:25:42.468 INFO  Successfully sent architecture data
01:25:44.101 INFO  Sensor cache published successfully
01:25:47.416 INFO  Analysis total time: 5:45.954 min
01:25:47.420 INFO  SonarScanner Engine completed successfully
01:25:47.533 INFO  EXECUTION SUCCESS
01:25:47.534 INFO  Total time: 5:51.974s
##[error]Coverage shard 1 tests failed (exit 100)
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining photocraft!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
