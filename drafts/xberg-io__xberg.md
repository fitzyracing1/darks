<!-- dark-draft: xberg-io/xberg -->
<!-- draft-state: ready -->
# Upstream issue draft: xberg-io/xberg

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/xberg-io/xberg/issues/new
- **Stars:** 9656 · **Generated:** 2026-12-05T12:38:43.768Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 4 workflows dark on main ("CI Rust", "CI Integrations", "CI E2E", +1 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI Rust (`.github/workflows/ci-rust.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/47507008616 — dark (conclusion: `failure`), 2026-12-05 09:59 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Job / step: `Rust (windows-latest, static-embeddings link)` → `Build xberg test harness (ocr + static-embeddings, real MSVC link)`
- Likely cause: function 'empty_dbf' is never used (crates/xberg/src/core/mime.rs:2621)

<details><summary>End of the job log</summary>

```
   Compiling jpeg-encoder v0.7.1
   Compiling hex v0.4.3
   Compiling memmap2 v0.9.12
   Compiling xberg-child-test v0.0.0 (D:\a\xberg\xberg\crates\xberg\tests\support\child-process)
   Compiling jotdown v0.10.0
   Compiling dotenvy v0.15.7
error: function `empty_dbf` is never used
##[error]    --> crates\xberg\src\core\mime.rs:2621:8
```

</details>

### CI Integrations (`.github/workflows/ci-integrations.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/47503875073 — dark (conclusion: `cancelled`), 2026-12-05 09:21 UTC
- Dark since: 2026-12-04 07:58 UTC (first run of the current streak)
- Job / step: `Build local integration bindings` → `Build abi3 Python wheel`
- Likely cause: Canceling since a higher priority waiting request for ci-integrations-refs/heads/main exists

<details><summary>End of the job log</summary>

```
   Compiling lru v0.19.2
   Compiling similar v3.2.1
   Compiling jotdown v0.10.0
   Compiling org v0.3.1
   Compiling minijinja v3.1.0
   Compiling xberg-py v1.6.0 (/home/runner/work/xberg/xberg/crates/xberg-py)
   Compiling pyo3-async-runtimes v0.30.0
##[error]The operation was canceled.
```

</details>

### CI E2E (`.github/workflows/ci-e2e.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/47503875050 — dark (conclusion: `cancelled`), 2026-12-05 09:21 UTC
- Dark since: 2026-12-04 07:58 UTC (first run of the current streak)
- Job / step: `Build FFI (aarch64-unknown-linux-gnu)` → `Build CLI`
- Likely cause: Canceling since a higher priority waiting request for ci-e2e-refs/heads/main exists

<details><summary>End of the job log</summary>

```
   Compiling darling_macro v0.20.11
   Compiling futures v0.3.34
   Compiling symphonia-core v0.6.1
   Compiling bstr v1.14.0
   Compiling crossbeam-channel v0.5.17
   Compiling iana-time-zone v0.1.65
   Compiling typewit v1.15.2
##[error]The operation was canceled.
```

</details>

### CI Focused PR (`.github/workflows/ci-focused-pr.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/47507008652 — dark (conclusion: `failure`), 2026-12-05 09:59 UTC
- Dark since: 2026-12-05 06:22 UTC (first run of the current streak)
- Job / step: `Focused pdf-table-paint` → `Run exact regression tests`
- Likely cause: function 'empty_dbf' is never used (crates/xberg/src/core/mime.rs:2621)

<details><summary>End of the job log</summary>

```
   Compiling xberg-child-test v0.0.0 (/home/runner/work/xberg/xberg/crates/xberg/tests/support/child-process)
   Compiling jotdown v0.10.0
   Compiling jpeg-encoder v0.7.1
   Compiling dotenvy v0.15.7
   Compiling hex v0.4.3
   Compiling pastey v0.2.3
error: function `empty_dbf` is never used
##[error]    --> crates/xberg/src/core/mime.rs:2621:8
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining xberg!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
