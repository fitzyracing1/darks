<!-- dark-draft: storytold/pdfcraft -->
<!-- draft-state: ready -->
# Upstream issue draft: storytold/pdfcraft

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/storytold/pdfcraft/issues/new
- **Stars:** 22377 · **Generated:** 2026-12-02T18:51:00.767Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("FreeBSD", "CI")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### FreeBSD (`.github/workflows/freebsd.yml`)

- Latest run on `main`: https://github.com/storytold/pdfcraft/actions/runs/46804164653 — dark (conclusion: `failure`), 2026-12-02 03:39 UTC
- Dark since: 2026-11-29 03:31 UTC (first run of the current streak)
- Job / step: `freebsd / FreeBSD 15 x86_64 (build + test)` → `Build and test`
- Likely cause: The action has timed out.

<details><summary>End of the job log</summary>

```
   Doc-tests pdfcraft_xfdf
running 0 tests
test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s
error: 3 targets failed:
    `-p pdfcraft --bin pdfcraft`
    `-p pdfcraft-ui-egui --test it`
    `-p pdfcraft-ui-egui --test page_shadows`
##[error]Process completed with exit code 101.
```

</details>

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/storytold/pdfcraft/actions/runs/46893652894 — dark (conclusion: `failure`), 2026-12-02 13:38 UTC
- Dark since: 2026-11-30 12:45 UTC (first run of the current streak)
- Job / step: `gate-windows / gate (windows-latest)` → `Gate`
- Likely cause: error: test failed, to rerun pass '-p pdfcraft-ui-egui --test it'

<details><summary>End of the job log</summary>

```
   5: core::ops::function::FnOnce::call_once
             at /rustc/20ddd01716a87c0fcf06ae4752d85a4abc15bcdf/library/core\src\ops\function.rs:250
note: Some details are omitted, run with `RUST_BACKTRACE=full` for a verbose backtrace.
failures:
    edit::format_text_font_picker_applies_document_font_to_added_text
test result: FAILED. 1611 passed; 1 failed; 9 ignored; 0 measured; 0 filtered out; finished in 459.05s
error: test failed, to rerun pass `-p pdfcraft-ui-egui --test it`
##[error]Process completed with exit code 101.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining pdfcraft!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
