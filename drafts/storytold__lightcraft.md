<!-- dark-draft: storytold/lightcraft -->
<!-- draft-state: ready -->
# Upstream issue draft: storytold/lightcraft

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/storytold/lightcraft/issues/new
- **Stars:** 16666 · **Generated:** 2026-12-03T07:01:36.520Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("SonarCloud", "FreeBSD", "Release")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### SonarCloud (`.github/workflows/sonarcloud.yml`)

- Latest run on `main`: https://github.com/storytold/lightcraft/actions/runs/47028278985 — dark (conclusion: `failure`), 2026-12-03 03:31 UTC
- Dark since: 2026-11-18 23:57 UTC (first run of the current streak)
- Job / step: `sonarcloud / SonarCloud Scan` → `Fail on Rust shard test failures`
- Likely cause: Coverage shard 7 tests failed (exit 100); analysis was still uploaded

<details><summary>End of the job log</summary>

```
05:10:08.087 INFO  Successfully sent architecture data
05:10:08.087 INFO  ------------- Upload SCA dependency files
05:10:10.120 INFO  Sensor cache published successfully
05:10:12.145 INFO  Analysis total time: 2:02.205 min
05:10:12.146 INFO  SonarScanner Engine completed successfully
05:10:12.622 INFO  EXECUTION SUCCESS
05:10:12.622 INFO  Total time: 2:08.255s
##[error]Coverage shard 7 tests failed (exit 100); analysis was still uploaded
```

</details>

### FreeBSD (`.github/workflows/freebsd.yml`)

- Latest run on `main`: https://github.com/storytold/lightcraft/actions/runs/47034783665 — dark (conclusion: `failure`), 2026-12-03 04:22 UTC
- Dark since: 2026-12-01 04:23 UTC (first run of the current streak)
- Job / step: `freebsd / FreeBSD 15 x86_64 (build + test)` → `Build and test`
- Likely cause: error: test failed, to rerun pass '-p lightcraft-ui-egui --lib'

<details><summary>End of the job log</summary>

```
thread 'tests::preview_limit::in_the_loupe::a_display_profile_keeps_the_compare_windows_at_one_to_one' (135090) panicked at crates/ui-egui/src/tests/preview_limit.rs:1484:13:
pane 0: both are painted
failures:
    tests::preview_limit::in_the_loupe::a_compare_window_lines_up_with_its_pane
    tests::preview_limit::in_the_loupe::a_display_profile_keeps_the_compare_windows_at_one_to_one
test result: FAILED. 3226 passed; 2 failed; 7 ignored; 0 measured; 0 filtered out; finished in 2183.20s
error: test failed, to rerun pass `-p lightcraft-ui-egui --lib`
##[error]Process completed with exit code 101.
```

</details>

### Release (`.github/workflows/release.yml`)

- Latest run on `main`: https://github.com/storytold/lightcraft/actions/runs/47019488474 — dark (conclusion: `failure`), 2026-12-03 02:24 UTC
- Dark since: 2026-12-03 02:24 UTC (first run of the current streak)
- Job / step: `release / FreeBSD aarch64` → `Set up the aarch64 cross toolchain`
- Likely cause: error: lang/rust is 1.98.1_1 for amd64 but 1.98.1 for aarch64; the standard library must match the compiler

<details><summary>End of the job log</summary>

```
pkg: SRV lookup failed for '_https._tcp.pkg.freebsd.org', falling back to https://pkg.freebsd.org
pkg: SRV lookup failed for '_https._tcp.pkg.freebsd.org', falling back to https://pkg.freebsd.org
pkg: SRV lookup failed for '_https._tcp.pkg.freebsd.org', falling back to https://pkg.freebsd.org
pkg: SRV lookup failed for '_https._tcp.pkg.freebsd.org', falling back to https://pkg.freebsd.org
pkg: SRV lookup failed for '_https._tcp.pkg.freebsd.org', falling back to https://pkg.freebsd.org
pkg: SRV lookup failed for '_https._tcp.pkg.freebsd.org', falling back to https://pkg.freebsd.org
error: lang/rust is 1.98.1_1 for amd64 but 1.98.1 for aarch64; the standard library must match the compiler
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining lightcraft!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
