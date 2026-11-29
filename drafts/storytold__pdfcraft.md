<!-- dark-draft: storytold/pdfcraft -->
<!-- draft-state: ready -->
# Upstream issue draft: storytold/pdfcraft

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/storytold/pdfcraft/issues/new
- **Stars:** 22054 · **Generated:** 2026-11-29T12:39:53.262Z
- Nothing in this file has been sent anywhere.

## Skipped: upstream already tracking

- Nightly macOS (`.github/workflows/nightly-macos.yml`): [issue #8595](https://github.com/storytold/pdfcraft/issues/8595) "CI: macOS-only breakage reaches main unnoticed (nightly macOS red since 2026-11-23)"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: 4 workflows dark on main ("CI", "Release", "Fuzz", +1 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/storytold/pdfcraft/actions/runs/46243355676 — dark (conclusion: `failure`), 2026-11-29 08:35 UTC
- Dark since: 2026-11-23 20:01 UTC (first run of the current streak)
- Job / step: `gate / gate (windows-latest)` → `Gate`
- Likely cause: error: test failed, to rerun pass '-p pdfcraft-ui-egui --test it'

<details><summary>End of the job log</summary>

```
  12: core::ops::function::FnOnce::call_once
             at /rustc/20ddd01716a87c0fcf06ae4752d85a4abc15bcdf/library/core\src\ops\function.rs:250
note: Some details are omitted, run with `RUST_BACKTRACE=full` for a verbose backtrace.
failures:
    text_select::selected_text_copy_with_formatting_honours_permissions
test result: FAILED. 1578 passed; 1 failed; 9 ignored; 0 measured; 0 filtered out; finished in 374.61s
error: test failed, to rerun pass `-p pdfcraft-ui-egui --test it`
##[error]Process completed with exit code 101.
```

</details>

### Release (`.github/workflows/release.yml`)

- Latest run on `main`: https://github.com/storytold/pdfcraft/actions/runs/46215920454 — dark (conclusion: `failure`), 2026-11-29 02:28 UTC
- Dark since: 2026-11-29 02:28 UTC (first run of the current streak)
- Job / step: `release / Web (wasm)` → `Build and zip`
- Likely cause: GitHub Actions has encountered an internal error when running your job.

### Fuzz (`.github/workflows/fuzz.yml`)

- Latest run on `main`: https://github.com/storytold/pdfcraft/actions/runs/46220147885 — dark (conclusion: `failure`), 2026-11-29 03:23 UTC
- Dark since: 2026-11-29 03:23 UTC (first run of the current streak)
- Likely cause: no cause found in annotations

### FreeBSD (`.github/workflows/freebsd.yml`)

- Latest run on `main`: https://github.com/storytold/pdfcraft/actions/runs/46220752071 — dark (conclusion: `failure`), 2026-11-29 03:31 UTC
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

If this is already known or expected, feel free to close. Thanks for maintaining pdfcraft!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
