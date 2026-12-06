<!-- dark-draft: xberg-io/xberg -->
<!-- draft-state: ready -->
# Upstream issue draft: xberg-io/xberg

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/xberg-io/xberg/issues/new
- **Stars:** 9663 · **Generated:** 2026-12-06T18:38:05.019Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("CI Rust", "CI E2E", "CI Focused PR")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI Rust (`.github/workflows/ci-rust.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/47649381314 — dark (conclusion: `failure`), 2026-12-06 12:27 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Job / step: `Rust (windows-latest)` → `Clippy Windows ORT surface`
- Likely cause: for loop over a single element (crates/xberg/tests/pdf_page_limit.rs:508)

<details><summary>End of the job log</summary>

```
    Checking wiremock v0.6.5
    Checking tokio-test v0.4.6
    Checking qrcode v0.15.0
    Checking xberg-child-test v0.0.0 (D:\a\xberg\xberg\crates\xberg\tests\support\child-process)
    Checking dotenvy v0.15.7
    Checking jpeg-encoder v0.7.1
error: for loop over a single element
##[error]   --> crates\xberg\tests\pdf_page_limit.rs:508:5
```

</details>

### CI E2E (`.github/workflows/ci-e2e.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/47649381253 — dark (conclusion: `failure`), 2026-12-06 12:27 UTC
- Dark since: 2026-12-04 07:58 UTC (first run of the current streak)
- Job / step: `E2E (dart)` → `Run e2e tests`
- Likely cause: The operation was canceled.

<details><summary>End of the job log</summary>

```
   Compiling delegate-attr v0.3.1
   Compiling fs2 v0.4.3
   Compiling minijinja v3.1.0
   Compiling xberg-dart v1.6.0 (/home/runner/work/xberg/xberg/packages/dart/rust)
   Compiling org v0.3.1
   Compiling jotdown v0.10.0
   Compiling similar v3.2.1
##[error]The runner has received a shutdown signal. This can happen when the runner service is stopped, or a manually started runner is canceled.
```

</details>

### CI Focused PR (`.github/workflows/ci-focused-pr.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/47669439050 — dark (conclusion: `failure`), 2026-12-06 15:51 UTC
- Dark since: 2026-12-06 12:26 UTC (first run of the current streak)
- Job / step: `Focused pdf-regression-pages` → `Run exact regression tests`
- Likely cause: [rust:test:focused-pr] ERROR task failed

<details><summary>End of the job log</summary>

```
note: Some details are omitted, run with `RUST_BACKTRACE=full` for a verbose backtrace.
failures:
    regression_pages_match_their_markdown_snapshots
test result: FAILED. 24 passed; 1 failed; 0 ignored; 0 measured; 0 filtered out; finished in 14.98s
error: test failed, to rerun pass `-p xberg --test pdf_regression_pages`
Finished in 117.96s
[rust:test:focused-pr] ERROR task failed
##[error]Process completed with exit code 101.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining xberg!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
