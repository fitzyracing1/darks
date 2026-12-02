<!-- dark-draft: storytold/lightcraft -->
<!-- draft-state: ready -->
# Upstream issue draft: storytold/lightcraft

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/storytold/lightcraft/issues/new
- **Stars:** 16636 · **Generated:** 2026-12-02T06:59:43.589Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("SonarCloud", "FreeBSD", "CI (Windows)")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### SonarCloud (`.github/workflows/sonarcloud.yml`)

- Latest run on `main`: https://github.com/storytold/lightcraft/actions/runs/46772644974 — dark (conclusion: `failure`), 2026-12-01 23:44 UTC
- Dark since: 2026-11-18 23:57 UTC (first run of the current streak)
- Job / step: `sonarcloud / Tests 1/8` → `Run this shard's tests`
- Likely cause: The job has exceeded the maximum execution time of 2h0m0s

<details><summary>End of the job log</summary>

```
        SLOW [>5040.000s] (───────) lightcraft-ui-egui tests::scan_probes::a_browse_through_dot_dot_reads_again_while_its_spelling_is_being_read
        SLOW [>5100.000s] (───────) lightcraft-ui-egui tests::scan_probes::a_browse_through_dot_dot_reads_again_while_its_spelling_is_being_read
        SLOW [>5160.000s] (───────) lightcraft-ui-egui tests::scan_probes::a_browse_through_dot_dot_reads_again_while_its_spelling_is_being_read
        SLOW [>5220.000s] (───────) lightcraft-ui-egui tests::scan_probes::a_browse_through_dot_dot_reads_again_while_its_spelling_is_being_read
        SLOW [>5280.000s] (───────) lightcraft-ui-egui tests::scan_probes::a_browse_through_dot_dot_reads_again_while_its_spelling_is_being_read
        SLOW [>5340.000s] (───────) lightcraft-ui-egui tests::scan_probes::a_browse_through_dot_dot_reads_again_while_its_spelling_is_being_read
        SLOW [>5400.000s] (───────) lightcraft-ui-egui tests::scan_probes::a_browse_through_dot_dot_reads_again_while_its_spelling_is_being_read
##[error]The operation was canceled.
```

</details>

### FreeBSD (`.github/workflows/freebsd.yml`)

- Latest run on `main`: https://github.com/storytold/lightcraft/actions/runs/46809504773 — dark (conclusion: `failure`), 2026-12-02 04:23 UTC
- Dark since: 2026-12-01 04:23 UTC (first run of the current streak)
- Job / step: `freebsd / FreeBSD 15 x86_64 (build + test)` → `Build and test`
- Likely cause: error: test failed, to rerun pass '-p lightcraft-engine --lib'

<details><summary>End of the job log</summary>

```
assertion `left == right` failed: a read that goes on is not stalled (it ran for 2.4s, the stall time is 500ms)
  left: Some(StalledRead { what: "job0", waited: 2.111828745s })
 right: None
failures:
    import::tests_pool::a_slow_read_that_keeps_progressing_is_never_named
test result: FAILED. 2089 passed; 1 failed; 8 ignored; 0 measured; 0 filtered out; finished in 139.83s
error: test failed, to rerun pass `-p lightcraft-engine --lib`
##[error]Process completed with exit code 101.
```

</details>

### CI (Windows) (`.github/workflows/ci-windows.yml`)

- Latest run on `main`: https://github.com/storytold/lightcraft/actions/runs/46772645104 — dark (conclusion: `failure`), 2026-12-01 23:44 UTC
- Dark since: 2026-12-01 23:43 UTC (first run of the current streak)
- Job / step: `gate-windows / gate (windows-latest)` → `Gate`
- Likely cause: error: 1 target failed:

<details><summary>End of the job log</summary>

```
test tests::hostile_handles_never_crash ... ok
test tests::an_unreadable_advanced_colour_state_is_unknown_rather_than_a_profile ... ok
test tests::utf16_text_stops_at_its_nul ... ok
test tests::the_desktop_monitor_names_a_profile_that_exists_or_windows_manages_colour ... ok
test result: ok. 6 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.02s
error: 1 target failed:
    `-p lightcraft-ui-egui --lib`
##[error]Process completed with exit code 101.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining lightcraft!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
