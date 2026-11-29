<!-- dark-draft: storytold/lightcraft -->
<!-- draft-state: ready -->
# Upstream issue draft: storytold/lightcraft

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/storytold/lightcraft/issues/new
- **Stars:** 16536 · **Generated:** 2026-11-29T00:57:10.775Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("SonarCloud", "FreeBSD")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### SonarCloud (`.github/workflows/sonarcloud.yml`)

- Latest run on `main`: https://github.com/storytold/lightcraft/actions/runs/46189058960 — dark (conclusion: `cancelled`), 2026-11-28 20:57 UTC
- Dark since: 2026-11-18 23:57 UTC (first run of the current streak)
- Job / step: `sonarcloud / Tests 3/8` → `Run this shard's tests`
- Likely cause: The job has exceeded the maximum execution time of 2h0m0s

<details><summary>End of the job log</summary>

```
        SLOW [>4560.000s] (───────) lightcraft-ui-egui tests::scan_probes::a_cancelled_scan_whose_worker_ends_without_a_result_is_not_a_failure
        SLOW [>4620.000s] (───────) lightcraft-ui-egui tests::scan_probes::a_cancelled_scan_whose_worker_ends_without_a_result_is_not_a_failure
        SLOW [>4680.000s] (───────) lightcraft-ui-egui tests::scan_probes::a_cancelled_scan_whose_worker_ends_without_a_result_is_not_a_failure
        SLOW [>4740.000s] (───────) lightcraft-ui-egui tests::scan_probes::a_cancelled_scan_whose_worker_ends_without_a_result_is_not_a_failure
        SLOW [>4800.000s] (───────) lightcraft-ui-egui tests::scan_probes::a_cancelled_scan_whose_worker_ends_without_a_result_is_not_a_failure
        SLOW [>4860.000s] (───────) lightcraft-ui-egui tests::scan_probes::a_cancelled_scan_whose_worker_ends_without_a_result_is_not_a_failure
        SLOW [>4920.000s] (───────) lightcraft-ui-egui tests::scan_probes::a_cancelled_scan_whose_worker_ends_without_a_result_is_not_a_failure
##[error]The operation was canceled.
```

</details>

### FreeBSD (`.github/workflows/freebsd.yml`)

- Latest run on `main`: https://github.com/storytold/lightcraft/actions/runs/46106772519 — dark (conclusion: `failure`), 2026-11-28 04:16 UTC
- Dark since: 2026-11-28 04:16 UTC (first run of the current streak)
- Job / step: `freebsd / FreeBSD 15 x86_64 (build + test)` → `Build and test`
- Likely cause: process didn't exit successfully: '/var/tmp/craft-target/debug/build/lightcraft/8feaa71e37e332de/out/lightcraft-8feaa71e37e332de' (signal: 11, SIGSEGV: invalid memory reference)

<details><summary>End of the job log</summary>

```
test window_gpu::tests::composition_only_changes_windows_dx12_presentation ... ok
test window_gpu::tests::marker_records_the_failed_renderer ... ok
test tests::ui_json_is_written_atomically ... ok
test window_gpu::tests::probe_fallback_is_silent ... ok
error: test failed, to rerun pass `-p lightcraft --bin lightcraft`
Caused by:
  process didn't exit successfully: `/var/tmp/craft-target/debug/build/lightcraft/8feaa71e37e332de/out/lightcraft-8feaa71e37e332de` (signal: 11, SIGSEGV: invalid memory reference)
##[error]Process completed with exit code 101.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining lightcraft!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
