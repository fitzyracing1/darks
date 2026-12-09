<!-- dark-draft: xberg-io/xberg -->
<!-- draft-state: ready -->
# Upstream issue draft: xberg-io/xberg

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/xberg-io/xberg/issues/new
- **Stars:** 9680 · **Generated:** 2026-12-09T18:39:51.195Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 8 workflows dark on main ("CI Rust", "CI E2E", "CI Focused PR", +5 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI Rust (`.github/workflows/ci-rust.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/48357807494 — dark (conclusion: `cancelled`), 2026-12-09 17:08 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Job / step: `Rust (windows-latest)`
- Likely cause: Canceling since a higher priority waiting request for ci-rust-refs/heads/main exists

### CI E2E (`.github/workflows/ci-e2e.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/48357807789 — dark (conclusion: `cancelled`), 2026-12-09 17:08 UTC
- Dark since: 2026-12-04 07:58 UTC (first run of the current streak)
- Job / step: `Build FFI (x86_64-unknown-linux-gnu)` → `Install system dependencies`
- Likely cause: Canceling since a higher priority waiting request for ci-e2e-refs/heads/main exists

<details><summary>End of the job log</summary>

```
-- Precompiled headers enabled for libtesseract (excluding architecture-specific files)
-- Configuring done (3.1s)
-- Generating done (0.0s)
-- Build files have been written to: /tmp/tmp.qQjOQKuUgU/tesseract-build
[  0%] Building CXX object CMakeFiles/libtesseract.dir/cmake_pch.hxx.gch
[  0%] Building CXX object CMakeFiles/libtesseract.dir/src/api/altorenderer.cpp.o
[  1%] Building CXX object CMakeFiles/libtesseract.dir/src/api/baseapi.cpp.o
##[error]The operation was canceled.
```

</details>

### CI Focused PR (`.github/workflows/ci-focused-pr.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/48357807986 — dark (conclusion: `cancelled`), 2026-12-09 17:08 UTC
- Dark since: 2026-12-08 22:30 UTC (first run of the current streak)
- Job / step: `Shipped license graphs`
- Likely cause: Canceling since a higher priority waiting request for ci-focused-pr-refs/heads/main-regressions exists

### CI Integrations (`.github/workflows/ci-integrations.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/48357807496 — dark (conclusion: `cancelled`), 2026-12-09 17:08 UTC
- Dark since: 2026-12-09 03:39 UTC (first run of the current streak)
- Job / step: `Build local integration bindings` → `Build abi3 Python wheel`
- Likely cause: Canceling since a higher priority waiting request for ci-integrations-refs/heads/main exists

<details><summary>End of the job log</summary>

```
   Compiling num_cpus v1.17.0
   Compiling arrayref v0.3.9
   Compiling pulldown-cmark-escape v0.11.0
   Compiling portable-atomic v1.15.0
   Compiling gearhash v0.1.4
   Compiling rustc-hash v2.1.3
   Compiling inotify-sys v0.1.8
##[error]The operation was canceled.
```

</details>

### CI Lint (`.github/workflows/ci-lint.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/48357808559 — dark (conclusion: `cancelled`), 2026-12-09 17:08 UTC
- Dark since: 2026-12-09 17:08 UTC (first run of the current streak)
- Job / step: `Alef-generated bindings freshness`
- Likely cause: Canceling since a higher priority waiting request for ci-lint-refs/heads/main exists

### CI Mobile (`.github/workflows/ci-mobile.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/48357807484 — dark (conclusion: `cancelled`), 2026-12-09 17:08 UTC
- Dark since: 2026-12-09 17:08 UTC (first run of the current streak)
- Job / step: `Android cargo check (arm64-v8a)` → `cargo ndk check xberg-ffi`
- Likely cause: Canceling since a higher priority waiting request for ci-mobile-refs/heads/main exists

<details><summary>End of the job log</summary>

```
    Checking xberg-native-pdf v1.6.0 (/home/runner/work/xberg/xberg/crates/xberg-native-pdf)
    Checking comrak v1.3.0
   Compiling xberg-ffi v1.6.0 (/home/runner/work/xberg/xberg/crates/xberg-ffi)
    Checking outlook-pst v1.2.0
    Checking rmcp v3.12.1
    Checking nom-exif v3.8.0
    Checking tower-http v0.7.1
##[error]The operation was canceled.
```

</details>

### CI Docker (`.github/workflows/ci-docker.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/48357807810 — dark (conclusion: `cancelled`), 2026-12-09 17:08 UTC
- Dark since: 2026-12-09 17:08 UTC (first run of the current streak)
- Job / step: `Docker (full)` → `Build Docker image`
- Likely cause: Canceling since a higher priority waiting request for ci-docker-refs/heads/main exists

<details><summary>End of the job log</summary>

```
#16 91.81 [ 10%] Building CXX object CMakeFiles/libtesseract.dir/src/ccmain/osdetect.cpp.o
#16 93.19 [ 10%] Building CXX object CMakeFiles/libtesseract.dir/src/ccmain/output.cpp.o
#16 94.38 [ 10%] Building CXX object CMakeFiles/libtesseract.dir/src/ccmain/pageiterator.cpp.o
#16 95.54 [ 11%] Building CXX object CMakeFiles/libtesseract.dir/src/ccmain/pagesegmain.cpp.o
#16 96.81 [ 11%] Building CXX object CMakeFiles/libtesseract.dir/src/ccmain/pagewalk.cpp.o
#16 97.75 [ 12%] Building CXX object CMakeFiles/libtesseract.dir/src/ccmain/par_control.cpp.o
#16 98.76 [ 12%] Building CXX object CMakeFiles/libtesseract.dir/src/ccmain/paragraphs.cpp.o
##[error]The operation was canceled.
```

</details>

### CI Docs (`.github/workflows/ci-docs.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/48357808289 — dark (conclusion: `cancelled`), 2026-12-09 17:08 UTC
- Dark since: 2026-12-09 17:08 UTC (first run of the current streak)
- Job / step: `docs / Build`
- Likely cause: Canceling since a higher priority waiting request for ci-docs-refs/heads/main exists

If this is already known or expected, feel free to close. Thanks for maintaining xberg!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
