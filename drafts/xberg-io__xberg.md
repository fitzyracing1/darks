<!-- dark-draft: xberg-io/xberg -->
<!-- draft-state: ready -->
# Upstream issue draft: xberg-io/xberg

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/xberg-io/xberg/issues/new
- **Stars:** 9656 · **Generated:** 2026-12-05T06:43:45.518Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 7 workflows dark on main ("CI Rust", "CI Lint", "CI Integrations", +4 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI Rust (`.github/workflows/ci-rust.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/47489056228 — dark (conclusion: `cancelled`), 2026-12-05 06:27 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Job / step: `Rust (windows-latest)` → `Install system dependencies`
- Likely cause: Canceling since a higher priority waiting request for ci-rust-refs/heads/main exists

<details><summary>End of the job log</summary>

```
Starting submission of boost-mpl:x64-windows-static-md@1.92.0 to 1 binary cache(s) in the background
Elapsed time to handle boost-mpl:x64-windows-static-md: 4 s
Completed submission of boost-utility:x64-windows-static-md@1.92.0 to 1 binary cache(s) in 65.5 ms
Installing 28/64 boost-function-types:x64-windows-static-md@1.92.0...
boost-function-types:x64-windows-static-md@1.92.0 package ABI: 0cb9d921f5e3ae8e568fd246589ddeaee38d5319850e31f64cc49cde2aea60d0
Building boost-function-types:x64-windows-static-md@1.92.0...
Downloading https://github.com/boostorg/function_types/archive/boost-1.92.0.tar.gz -> boostorg-function_types-boost-1.92.0.tar.gz
##[error]The operation was canceled.
```

</details>

### CI Lint (`.github/workflows/ci-lint.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/47489056579 — dark (conclusion: `cancelled`), 2026-12-05 06:27 UTC
- Dark since: 2026-12-02 06:45 UTC (first run of the current streak)
- Job / step: `Docs snippets gate`
- Likely cause: Canceling since a higher priority waiting request for ci-lint-refs/heads/main exists

### CI Integrations (`.github/workflows/ci-integrations.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/47489056311 — dark (conclusion: `cancelled`), 2026-12-05 06:27 UTC
- Dark since: 2026-12-04 07:58 UTC (first run of the current streak)
- Job / step: `Build local integration bindings` → `Install system dependencies`
- Likely cause: Canceling since a higher priority waiting request for ci-integrations-refs/heads/main exists

<details><summary>End of the job log</summary>

```
[ 68%] Building CXX object CMakeFiles/libtesseract.dir/src/textord/ccnontextdetect.cpp.o
[ 68%] Building CXX object CMakeFiles/libtesseract.dir/src/textord/cjkpitch.cpp.o
[ 69%] Building CXX object CMakeFiles/libtesseract.dir/src/textord/colfind.cpp.o
[ 69%] Building CXX object CMakeFiles/libtesseract.dir/src/textord/colpartition.cpp.o
[ 70%] Building CXX object CMakeFiles/libtesseract.dir/src/textord/colpartitiongrid.cpp.o
[ 70%] Building CXX object CMakeFiles/libtesseract.dir/src/textord/colpartitionset.cpp.o
[ 70%] Building CXX object CMakeFiles/libtesseract.dir/src/textord/devanagari_processing.cpp.o
##[error]The operation was canceled.
```

</details>

### CI E2E (`.github/workflows/ci-e2e.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/47489056337 — dark (conclusion: `cancelled`), 2026-12-05 06:27 UTC
- Dark since: 2026-12-04 07:58 UTC (first run of the current streak)
- Job / step: `Build FFI (x86_64-unknown-linux-gnu)` → `Build FFI library`
- Likely cause: Canceling since a higher priority waiting request for ci-e2e-refs/heads/main exists

<details><summary>End of the job log</summary>

```
    |
  1 | macro_rules! test_println {
  2 |     ($($arg:tt)*) => {
  3 |         if cfg!(test) && cfg!(slab_print) {
    |                               ^^^^^^^^^^
    |
   ::: /home/runner/.cargo/registry/src/index.crates.io-1949cf8c6b5b557f/sharded-slab-0.1.7/src/shard.rs:111:9
##[error]The operation was canceled.
```

</details>

### CI Mobile (`.github/workflows/ci-mobile.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/47489056354 — dark (conclusion: `cancelled`), 2026-12-05 06:27 UTC
- Dark since: 2026-12-05 06:22 UTC (first run of the current streak)
- Job / step: `Android cargo check (x86_64)`
- Likely cause: Canceling since a higher priority waiting request for ci-mobile-refs/heads/main exists

### CI Docs (`.github/workflows/ci-docs.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/47488607078 — dark (conclusion: `cancelled`), 2026-12-05 06:22 UTC
- Dark since: 2026-12-05 06:22 UTC (first run of the current streak)
- Job / step: `docs / Deploy`
- Likely cause: Canceling since a higher priority waiting request for ci-docs-refs/heads/main exists

### CI Focused PR (`.github/workflows/ci-focused-pr.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/47489056316 — dark (conclusion: `cancelled`), 2026-12-05 06:27 UTC
- Dark since: 2026-12-05 06:22 UTC (first run of the current streak)
- Job / step: `Focused pdf-table-paint`
- Likely cause: Canceling since a higher priority waiting request for ci-focused-pr-refs/heads/main-regressions exists

If this is already known or expected, feel free to close. Thanks for maintaining xberg!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
