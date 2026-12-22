<!-- dark-draft: xberg-io/xberg -->
<!-- draft-state: ready -->
# Upstream issue draft: xberg-io/xberg

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/xberg-io/xberg/issues/new
- **Stars:** 9732 · **Generated:** 2026-12-22T12:39:26.553Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 9 workflows dark on main ("CI Rust", "CI E2E", "CI Integrations", +6 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI Rust (`.github/workflows/ci-rust.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51037726046 — dark (conclusion: `cancelled`), 2026-12-22 10:46 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Job / step: `Rust tests (ubuntu-24.04-arm, lib-and-integration-0)` → `Run tests (lib,integration, shard 0/2)`
- Likely cause: Canceling since a higher priority waiting request for ci-rust-refs/heads/main exists

<details><summary>End of the job log</summary>

```
     Running `sccache /home/runner/.rustup/toolchains/1.100.1-aarch64-unknown-linux-gnu/bin/rustc --crate-name issue_797_preset_embedding_regression --edition=2024 crates/xberg/tests/issue_797_preset_embedding_regressio…
     Running `sccache /home/runner/.rustup/toolchains/1.100.1-aarch64-unknown-linux-gnu/bin/rustc --crate-name issue_odt_odf_extraction_defects --edition=2024 crates/xberg/tests/issue_odt_odf_extraction_defects.rs --err…
     Running `sccache /home/runner/.rustup/toolchains/1.100.1-aarch64-unknown-linux-gnu/bin/rustc --crate-name jats_extractor_tests --edition=2024 crates/xberg/tests/jats_extractor_tests.rs --error-format=json --json=di…
     Running `sccache /home/runner/.rustup/toolchains/1.100.1-aarch64-unknown-linux-gnu/bin/rustc --crate-name jats_history_date_type_multibyte --edition=2024 crates/xberg/tests/jats_history_date_type_multibyte.rs --err…
     Running `sccache /home/runner/.rustup/toolchains/1.100.1-aarch64-unknown-linux-gnu/bin/rustc --crate-name jsonl_integration --edition=2024 crates/xberg/tests/jsonl_integration.rs --error-format=json --json=diagnost…
     Running `sccache /home/runner/.rustup/toolchains/1.100.1-aarch64-unknown-linux-gnu/bin/rustc --crate-name kept_native_content --edition=2024 crates/xberg/tests/kept_native_content.rs --error-format=json --json=diag…
     Running `sccache /home/runner/.rustup/toolchains/1.100.1-aarch64-unknown-linux-gnu/bin/rustc --crate-name late_interaction_preset_live --edition=2024 crates/xberg/tests/late_interaction_preset_live.rs --error-forma…
##[error]The operation was canceled.
```

</details>

### CI E2E (`.github/workflows/ci-e2e.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51037725982 — dark (conclusion: `cancelled`), 2026-12-22 10:46 UTC
- Dark since: 2026-12-04 07:58 UTC (first run of the current streak)
- Job / step: `E2E (go)` → `Install system dependencies`
- Likely cause: Canceling since a higher priority waiting request for ci-e2e-refs/heads/main exists

<details><summary>End of the job log</summary>

```
[ 14%] Building CXX object CMakeFiles/libtesseract.dir/src/ccmain/recogtraining.cpp.o
[ 14%] Building CXX object CMakeFiles/libtesseract.dir/src/ccmain/reject.cpp.o
[ 15%] Building CXX object CMakeFiles/libtesseract.dir/src/ccmain/resultiterator.cpp.o
[ 15%] Building CXX object CMakeFiles/libtesseract.dir/src/ccmain/superscript.cpp.o
[ 15%] Building CXX object CMakeFiles/libtesseract.dir/src/ccmain/tessbox.cpp.o
[ 16%] Building CXX object CMakeFiles/libtesseract.dir/src/ccmain/tessedit.cpp.o
[ 16%] Building CXX object CMakeFiles/libtesseract.dir/src/ccmain/tesseractclass.cpp.o
##[error]The operation was canceled.
```

</details>

### CI Integrations (`.github/workflows/ci-integrations.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51037726054 — dark (conclusion: `cancelled`), 2026-12-22 10:46 UTC
- Dark since: 2026-12-09 03:39 UTC (first run of the current streak)
- Job / step: `Build local integration bindings` → `Build Node package`
- Likely cause: Canceling since a higher priority waiting request for ci-integrations-refs/heads/main exists

<details><summary>End of the job log</summary>

```
   Compiling ctor v1.0.14
   Compiling org v0.3.1
   Compiling similar v3.2.1
   Compiling nohash-hasher v0.2.0
   Compiling minijinja v3.1.0
   Compiling jotdown v0.10.0
   Compiling napi-derive v3.8.0
##[error]The operation was canceled.
```

</details>

### CI Focused PR (`.github/workflows/ci-focused-pr.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51037726059 — dark (conclusion: `failure`), 2026-12-22 10:46 UTC
- Dark since: 2026-12-16 01:17 UTC (first run of the current streak)
- Job / step: `Shipped license graphs` → `Check the third-party notice bundle is current`
- Likely cause: /home/runner/work/xberg/xberg/THIRD_PARTY_LICENSES.md is stale at line 14:

<details><summary>End of the job log</summary>

```
ok   xberg-wasm (default): 0 errors, 45 warnings, 741 licenses accepted
ok   xberg-swift (default): 0 errors, 26 warnings, 861 licenses accepted
ok   xberg-dart (default): 0 errors, 28 warnings, 861 licenses accepted
ok   xberg_nif (default): 0 errors, 33 warnings, 823 licenses accepted
ok   xberg-rb (default): 0 errors, 30 warnings, 837 licenses accepted
checked 12 graphs; 14 license exceptions, each matched by at least one graph
[notices:check] $ python3 scripts/ci/generate-notices.py --check
##[error]/home/runner/work/xberg/xberg/THIRD_PARTY_LICENSES.md is stale at line 14:
```

</details>

### CI Lint (`.github/workflows/ci-lint.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51037726751 — dark (conclusion: `failure`), 2026-12-22 10:46 UTC
- Dark since: 2026-12-16 22:35 UTC (first run of the current streak)
- Job / step: `Alef-generated bindings freshness` → `Verify alef-generated bindings are current`
- Likely cause: left behind trailing whitespace

<details><summary>End of the job log</summary>

```
 WARN rustfmt failed, could not format /home/runner/work/xberg/xberg/crates/xberg-py/src/lib.rs: error[internal]: left behind trailing whitespace
     --> <stdin>:52214:52214:1
      |
52214 |
      | ^^^^^^^^
      |
error[internal]: left behind trailing whitespace
##[error]     --> <stdin>:52299:52299:1
```

</details>

### CI Scripts (`.github/workflows/ci-scripts.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51037726100 — dark (conclusion: `failure`), 2026-12-22 10:46 UTC
- Dark since: 2026-12-18 21:31 UTC (first run of the current streak)
- Job / step: `Bats on macos-26` → `Run the shell contract tests`
- Likely cause: ok 856 WASM test runner should propagate the actual wasm-pack test failure

<details><summary>End of the job log</summary>

```
ok 855 WASM test runner should reject a failing executed POSIX probe rather than only checking the binary exists
ok 856 WASM test runner should propagate the actual wasm-pack test failure
The following warnings were encountered during tests:
BW02: Using flags on `run` requires at least BATS_VERSION=1.5.0. Use `bats_require_minimum_version 1.5.0` to fix this message.
      (from function `bats_warn_minimum_guaranteed_version' in file /Users/runner/work/_temp/bats/bats-core-1.14.0/lib/bats-core/warnings.bash, line 32,
       from function `run' in file /Users/runner/work/_temp/bats/bats-core-1.14.0/lib/bats-core/test_functions.bash, line 359,
       in test file scripts/tests/bats/benchmark_liteparse.bats, line 26)
##[error]Process completed with exit code 1.
```

</details>

### CI Corpus Baseline (`.github/workflows/ci-corpus-baseline.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/50962794612 — dark (conclusion: `failure`), 2026-12-22 03:24 UTC
- Dark since: 2026-12-21 03:26 UTC (first run of the current streak)
- Job / step: `Build the CLI` → `Build the release CLI`
- Likely cause: associated function 'new' is never used (crates/xberg/src/paddle_ocr/backend.rs:245)

<details><summary>End of the job log</summary>

```
   Compiling minijinja v3.1.0
   Compiling org v0.3.1
   Compiling xberg-cli v2.0.0 (/home/runner/work/xberg/xberg/crates/xberg-cli)
   Compiling similar v3.2.1
   Compiling jotdown v0.10.0
   Compiling clap_complete v4.6.12
error: associated function `new` is never used
##[error]   --> crates/xberg/src/paddle_ocr/backend.rs:245:8
```

</details>

### CI Pdfium Scheduled (`.github/workflows/ci-pdfium-scheduled.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/50735699413 — dark (conclusion: `failure`), 2026-12-21 05:30 UTC
- Dark since: 2026-12-21 05:30 UTC (first run of the current streak)
- Job / step: `Pinned build (ubuntu-latest)` → `Test against the pinned build`
- Likely cause: function 'normalize_page_content' is never used (crates/xberg/src/core/pipeline/features.rs:70)

<details><summary>End of the job log</summary>

```
   Compiling pastey v0.2.3
   Compiling hex v0.4.3
   Compiling jotdown v0.10.0
   Compiling jpeg-encoder v0.7.1
   Compiling dotenvy v0.15.7
   Compiling xberg-child-test v0.0.0 (/home/runner/work/xberg/xberg/crates/xberg/tests/support/child-process)
error: unused import: `super::*`
##[error] --> crates/xberg/src/pdf/structure/pipeline/tests/table_model_parallelism.rs:1:5
```

</details>

### CI Newest Dependencies (`.github/workflows/ci-newest-deps.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/50974601444 — dark (conclusion: `failure`), 2026-12-22 04:44 UTC
- Dark since: 2026-12-22 04:44 UTC (first run of the current streak)
- Job / step: `Newest compatible dependencies` → `Check the shipped feature closure`
- Likely cause: this function has too many arguments (8/7) (crates/xberg/src/extractors/pdf/extraction.rs:466)

<details><summary>End of the job log</summary>

```
    Checking wiremock v0.6.5
    Checking tokio-test v0.4.6
    Checking qrcode v0.15.0
    Checking jpeg-encoder v0.7.1
    Checking dotenvy v0.15.7
    Checking xberg-child-test v0.0.0 (/home/runner/work/xberg/xberg/crates/xberg/tests/support/child-process)
error[E0308]: mismatched types
##[error]   --> crates/xberg/src/extractors/pdf/ocr/read_reuse_tests.rs:565:73
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining xberg!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
