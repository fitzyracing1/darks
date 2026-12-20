<!-- dark-draft: xberg-io/xberg -->
<!-- draft-state: ready -->
# Upstream issue draft: xberg-io/xberg

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/xberg-io/xberg/issues/new
- **Stars:** 9720 · **Generated:** 2026-12-20T06:40:22.542Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Skipped: upstream already tracking

- CI E2E (`.github/workflows/ci-e2e.yaml`): [issue #4315](https://github.com/xberg-io/xberg/issues/4315) "ci(e2e): nine E2E legs fail on main"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: 6 workflows dark on main ("CI Rust", "CI Integrations", "CI Focused PR", +3 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI Rust (`.github/workflows/ci-rust.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/50590336671 — dark (conclusion: `cancelled`), 2026-12-20 06:17 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Job / step: `Rust tests (macos-26, integration-1-and-workspace)`
- Likely cause: Canceling since a higher priority waiting request for ci-rust-refs/heads/main exists

### CI Integrations (`.github/workflows/ci-integrations.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/50590336642 — dark (conclusion: `cancelled`), 2026-12-20 06:17 UTC
- Dark since: 2026-12-09 03:39 UTC (first run of the current streak)
- Job / step: `Build local integration bindings` → `Install system dependencies`
- Likely cause: Canceling since a higher priority waiting request for ci-integrations-refs/heads/main exists

<details><summary>End of the job log</summary>

```
[ 83%] Building C object src/CMakeFiles/leptonica.dir/rotateshear.c.o
[ 83%] Building C object src/CMakeFiles/leptonica.dir/runlength.c.o
[ 84%] Building C object src/CMakeFiles/leptonica.dir/sarray1.c.o
[ 84%] Building C object src/CMakeFiles/leptonica.dir/sarray2.c.o
[ 85%] Building C object src/CMakeFiles/leptonica.dir/scale1.c.o
[ 85%] Building C object src/CMakeFiles/leptonica.dir/scale2.c.o
[ 86%] Building C object src/CMakeFiles/leptonica.dir/seedfill.c.o
##[error]The operation was canceled.
```

</details>

### CI Focused PR (`.github/workflows/ci-focused-pr.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/50590336626 — dark (conclusion: `cancelled`), 2026-12-20 06:17 UTC
- Dark since: 2026-12-16 01:17 UTC (first run of the current streak)
- Job / step: `Word check of the changed formats` → `Run ./.github/actions/install-system-deps`
- Likely cause: Canceling since a higher priority waiting request for ci-focused-pr-refs/heads/main-regressions exists

<details><summary>End of the job log</summary>

```
[  3%] Building CXX object CMakeFiles/libtesseract.dir/src/api/pdfrenderer.cpp.o
[  4%] Building CXX object CMakeFiles/libtesseract.dir/src/api/renderer.cpp.o
[  4%] Building CXX object CMakeFiles/libtesseract.dir/src/api/wordstrboxrenderer.cpp.o
[  5%] Building CXX object CMakeFiles/libtesseract.dir/src/ccmain/adaptions.cpp.o
[  5%] Building CXX object CMakeFiles/libtesseract.dir/src/ccmain/applybox.cpp.o
[  5%] Building CXX object CMakeFiles/libtesseract.dir/src/ccmain/control.cpp.o
[  6%] Building CXX object CMakeFiles/libtesseract.dir/src/ccmain/docqual.cpp.o
##[error]The operation was canceled.
```

</details>

### CI Lint (`.github/workflows/ci-lint.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/50590555080 — dark (conclusion: `cancelled`), 2026-12-20 06:20 UTC
- Dark since: 2026-12-16 22:35 UTC (first run of the current streak)
- Job / step: `Docs snippets gate` → `Run docs snippets gate`
- Likely cause: Canceling since a higher priority waiting request for ci-lint-refs/heads/main exists

<details><summary>End of the job log</summary>

```
 INFO Finished batched snippet validation language=elixir snippet_count=113 duration_ms=375
 INFO Starting batched snippet validation language=rust snippet_count=172 timeout_secs=39600
 INFO Finished batched snippet validation language=ruby snippet_count=144 duration_ms=618
 INFO Finished batched snippet validation language=c snippet_count=112 duration_ms=2526
 INFO Finished batched snippet validation language=csharp snippet_count=147 duration_ms=25759
 WARN First snippet validation unavailability for this language language=csharp path=docs-site/src/snippets/api_server/csharp.md line=1 snippet_count=147 unresolved_dependency=true error=could not validate at compile: c…
 WARN Finished snippet validation for this language with every result unvalidated language=csharp unavailable=147 snippet_count=147
##[error]The operation was canceled.
```

</details>

### CI Scripts (`.github/workflows/ci-scripts.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/50586482415 — dark (conclusion: `failure`), 2026-12-20 05:32 UTC
- Dark since: 2026-12-18 21:31 UTC (first run of the current streak)
- Job / step: `Bats on macos-26` → `Run the shell contract tests`
- Likely cause: ok 851 WASM test runner should propagate the actual wasm-pack test failure

<details><summary>End of the job log</summary>

```
ok 850 WASM test runner should reject a failing executed POSIX probe rather than only checking the binary exists
ok 851 WASM test runner should propagate the actual wasm-pack test failure
The following warnings were encountered during tests:
BW02: Using flags on `run` requires at least BATS_VERSION=1.5.0. Use `bats_require_minimum_version 1.5.0` to fix this message.
      (from function `bats_warn_minimum_guaranteed_version' in file /Users/runner/work/_temp/bats/bats-core-1.14.0/lib/bats-core/warnings.bash, line 32,
       from function `run' in file /Users/runner/work/_temp/bats/bats-core-1.14.0/lib/bats-core/test_functions.bash, line 359,
       in test file scripts/tests/bats/benchmark_liteparse.bats, line 26)
##[error]Process completed with exit code 1.
```

</details>

### CI Mobile (`.github/workflows/ci-mobile.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/50590336623 — dark (conclusion: `cancelled`), 2026-12-20 06:17 UTC
- Dark since: 2026-12-20 05:32 UTC (first run of the current streak)
- Job / step: `iOS cargo check (aarch64-apple-ios)` → `cargo check xberg-dart`
- Likely cause: Canceling since a higher priority waiting request for ci-mobile-refs/heads/main exists

<details><summary>End of the job log</summary>

```
    Checking nom-language v0.1.0
    Checking string-interner v0.20.0
   Compiling phf_codegen v0.14.0
    Checking approx v0.5.1
    Checking raw-cpuid v11.6.0
   Compiling blake3 v1.8.9
    Checking byteorder-lite v0.1.0
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining xberg!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
