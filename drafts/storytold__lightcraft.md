<!-- dark-draft: storytold/lightcraft -->
<!-- draft-state: ready -->
# Upstream issue draft: storytold/lightcraft

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/storytold/lightcraft/issues/new
- **Stars:** 16651 · **Generated:** 2026-12-02T18:51:00.767Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("SonarCloud", "FreeBSD")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### SonarCloud (`.github/workflows/sonarcloud.yml`)

- Latest run on `main`: https://github.com/storytold/lightcraft/actions/runs/46904175817 — dark (conclusion: `failure`), 2026-12-02 14:34 UTC
- Dark since: 2026-11-18 23:57 UTC (first run of the current streak)
- Job / step: `sonarcloud / SonarCloud Scan` → `Fail on Rust shard test failures`
- Likely cause: Coverage shard 8 tests failed (exit 100); analysis was still uploaded

<details><summary>End of the job log</summary>

```
17:00:22.174 INFO  Successfully sent architecture data
17:00:22.175 INFO  ------------- Upload SCA dependency files
17:00:23.583 INFO  Sensor cache published successfully
17:00:25.038 INFO  Analysis total time: 2:00.091 min
17:00:25.041 INFO  SonarScanner Engine completed successfully
17:00:25.490 INFO  EXECUTION SUCCESS
17:00:25.491 INFO  Total time: 2:05.806s
##[error]Coverage shard 1 tests failed (exit 100); analysis was still uploaded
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

If this is already known or expected, feel free to close. Thanks for maintaining lightcraft!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
