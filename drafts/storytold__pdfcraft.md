<!-- dark-draft: storytold/pdfcraft -->
<!-- draft-state: ready -->
# Upstream issue draft: storytold/pdfcraft

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/storytold/pdfcraft/issues/new
- **Stars:** 22484 · **Generated:** 2026-12-04T01:34:28.574Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("FreeBSD", "Release", "CI")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### FreeBSD (`.github/workflows/freebsd.yml`)

- Latest run on `main`: https://github.com/storytold/pdfcraft/actions/runs/47029365476 — dark (conclusion: `failure`), 2026-12-03 03:39 UTC
- Dark since: 2026-11-29 03:31 UTC (first run of the current streak)
- Job / step: `freebsd / FreeBSD 15 x86_64 (build + test)` → `Build and test`
- Likely cause: error: 1 target failed:

<details><summary>End of the job log</summary>

```
running 0 tests
test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s
   Doc-tests pdfcraft_xfdf
running 0 tests
test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s
error: 1 target failed:
    `-p pdfcraft-ui-egui --test it`
##[error]Process completed with exit code 101.
```

</details>

### Release (`.github/workflows/release.yml`)

- Latest run on `main`: https://github.com/storytold/pdfcraft/actions/runs/47021330461 — dark (conclusion: `failure`), 2026-12-03 02:38 UTC
- Dark since: 2026-12-03 02:38 UTC (first run of the current streak)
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

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/storytold/pdfcraft/actions/runs/47231305960 — dark (conclusion: `failure`), 2026-12-03 23:52 UTC
- Dark since: 2026-12-03 14:39 UTC (first run of the current streak)
- Job / step: `gate-windows / gate (windows-latest)` → `Gate`
- Likely cause: Process completed with exit code 100.

<details><summary>End of the job log</summary>

```
        PASS [   5.338s] (5716/5718) pdfcraft-ui-egui::perf panels_build_only_the_rows_in_view
        PASS [   1.294s] (5717/5718) pdfcraft-ui-egui::perf wheel_frames_build_only_the_pages_in_view
        PASS [  35.995s] (5718/5718) pdfcraft-ui-egui::play play_sessions_fetch_paragraph_bugs
────────────
     Summary [ 582.056s] 5718 tests run: 5717 passed (1 leaky), 1 failed, 29 skipped
        FAIL [   0.174s] ( 106/5718) pdfcraft-automation batch::tests::batch_log_reports_success_error_and_escaped_paths
error: test run failed
##[error]Process completed with exit code 100.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining pdfcraft!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
