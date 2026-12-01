<!-- dark-draft: storytold/lightcraft -->
<!-- draft-state: ready -->
# Upstream issue draft: storytold/lightcraft

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/storytold/lightcraft/issues/new
- **Stars:** 16606 · **Generated:** 2026-12-01T07:00:37.107Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("SonarCloud", "Release", "FreeBSD")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### SonarCloud (`.github/workflows/sonarcloud.yml`)

- Latest run on `main`: https://github.com/storytold/lightcraft/actions/runs/46332729259 — dark (conclusion: `failure`), 2026-11-30 01:05 UTC
- Dark since: 2026-11-18 23:57 UTC (first run of the current streak)
- Job / step: `sonarcloud / SonarCloud Scan` → `Fail on Rust shard test failures`
- Likely cause: Coverage shard 7 tests failed (exit 100); analysis was still uploaded

<details><summary>End of the job log</summary>

```
03:05:29.515 INFO  Successfully sent architecture data
03:05:29.516 INFO  ------------- Upload SCA dependency files
03:05:30.699 INFO  Sensor cache published successfully
03:05:32.121 INFO  Analysis total time: 1:49.587 min
03:05:32.122 INFO  SonarScanner Engine completed successfully
03:05:32.653 INFO  EXECUTION SUCCESS
03:05:32.654 INFO  Total time: 1:55.573s
##[error]Coverage shard 1 tests failed (exit 100); analysis was still uploaded
```

</details>

### Release (`.github/workflows/release.yml`)

- Latest run on `main`: https://github.com/storytold/lightcraft/actions/runs/46560802631 — dark (conclusion: `failure`), 2026-12-01 02:24 UTC
- Dark since: 2026-12-01 02:24 UTC (first run of the current streak)
- Job / step: `release / Web (wasm)` → `Run storytold/craft-common-actions/actions/install-trunk@main`
- Likely cause: curl: (22) The requested URL returned error: 618

<details><summary>End of the job log</summary>

```
  - /home/runner/work/lightcraft/lightcraft/crates/ui-egui/Cargo.toml
  - /home/runner/work/lightcraft/lightcraft/crates/wincolor/Cargo.toml
  - /home/runner/work/lightcraft/lightcraft/xtask/Cargo.toml
... Restoring cache ...
No cache found.
##[start-action display=Install trunk;id=__storytold_craft-common-actions.__run]
curl: (22) The requested URL returned error: 618
##[error]Process completed with exit code 22.
```

</details>

### FreeBSD (`.github/workflows/freebsd.yml`)

- Latest run on `main`: https://github.com/storytold/lightcraft/actions/runs/46575387874 — dark (conclusion: `failure`), 2026-12-01 04:23 UTC
- Dark since: 2026-12-01 04:23 UTC (first run of the current streak)
- Job / step: `freebsd / FreeBSD 15 x86_64 (build + test)` → `Build and test`
- Likely cause: error: test failed, to rerun pass '-p lightcraft-engine --lib'

<details><summary>End of the job log</summary>

```
assertion `left == right` failed: a read that goes on is not stalled (it ran for 2.4s, the stall time is 500ms)
  left: Some(StalledRead { what: "job0", waited: 2.128008452s })
 right: None
failures:
    import::tests_pool::a_slow_read_that_keeps_progressing_is_never_named
test result: FAILED. 2062 passed; 1 failed; 8 ignored; 0 measured; 0 filtered out; finished in 211.96s
error: test failed, to rerun pass `-p lightcraft-engine --lib`
##[error]Process completed with exit code 101.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining lightcraft!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
