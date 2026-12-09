<!-- dark-draft: xberg-io/xberg -->
<!-- draft-state: ready -->
# Upstream issue draft: xberg-io/xberg

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/xberg-io/xberg/issues/new
- **Stars:** 9678 · **Generated:** 2026-12-09T12:47:44.899Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 5 workflows dark on main ("CI Rust", "CI E2E", "CI Focused PR", +2 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI Rust (`.github/workflows/ci-rust.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/48269336057 — dark (conclusion: `cancelled`), 2026-12-09 09:18 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Job / step: `Rust (ubuntu-24.04)` → `Run tests`
- Likely cause: Canceling since a higher priority waiting request for ci-rust-refs/heads/main exists

<details><summary>End of the job log</summary>

```
test automatic_ocr_keeps_words_that_a_glued_native_token_hides_on_a_table_page ... ok
test automatic_ocr_returns_a_neighbouring_clean_table_page_once ... ok
test automatic_ocr_returns_a_page_once_when_its_underscores_hang_below_their_lines has been running for over 60 seconds
test automatic_ocr_returns_a_table_page_once_when_native_text_holds_every_word ... ok
test helpers::tests::test_get_test_documents_dir ... ok
test helpers::tests::test_test_documents_available ... ok
test automatic_ocr_returns_a_table_page_once_when_a_cell_starts_with_a_pipe ... ok
##[error]The operation was canceled.
```

</details>

### CI E2E (`.github/workflows/ci-e2e.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/48269336326 — dark (conclusion: `cancelled`), 2026-12-09 09:18 UTC
- Dark since: 2026-12-04 07:58 UTC (first run of the current streak)
- Job / step: `E2E (dart)` → `Run e2e tests`
- Likely cause: The operation was canceled.

<details><summary>End of the job log</summary>

```
   Compiling delegate-attr v0.3.1
   Compiling fs2 v0.4.3
   Compiling xberg-dart v1.6.0 (/home/runner/work/xberg/xberg/packages/dart/rust)
   Compiling org v0.3.1
   Compiling jotdown v0.10.0
   Compiling similar v3.2.1
   Compiling minijinja v3.1.0
##[error]The runner has received a shutdown signal. This can happen when the runner service is stopped, or a manually started runner is canceled.
```

</details>

### CI Focused PR (`.github/workflows/ci-focused-pr.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/48269335936 — dark (conclusion: `failure`), 2026-12-09 09:18 UTC
- Dark since: 2026-12-08 22:30 UTC (first run of the current streak)
- Job / step: `Focused pdf-ocr` → `Verify Khmer recovery with the implicit Paddle fallback enabled`
- Likely cause: test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 9439 filtered out; finished in 0.00s

<details><summary>End of the job log</summary>

```
test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 9438 filtered out; finished in 0.15s
Focused pdf-sparse-paddle suite passed 16 exact tests
Finished in 271.86s
    Finished `test` profile [unoptimized] target(s) in 0.31s
     Running unittests src/lib.rs (target/debug/build/xberg/ec028c16a482bb0f/out/xberg-ec028c16a482bb0f)
running 0 tests
test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 9439 filtered out; finished in 0.00s
##[error]Process completed with exit code 1.
```

</details>

### CI Integrations (`.github/workflows/ci-integrations.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/48269335962 — dark (conclusion: `cancelled`), 2026-12-09 09:18 UTC
- Dark since: 2026-12-09 03:39 UTC (first run of the current streak)
- Job / step: `Build local integration bindings` → `Build and stage Java binding`
- Likely cause: Canceling since a higher priority waiting request for ci-integrations-refs/heads/main exists

<details><summary>End of the job log</summary>

```
   Compiling fs2 v0.4.3
   Compiling memmap2 v0.9.12
   Compiling org v0.3.1
   Compiling similar v3.2.1
   Compiling minijinja v3.1.0
   Compiling jotdown v0.10.0
   Compiling strsim v0.11.1
##[error]The operation was canceled.
```

</details>

### CI Scripts (`.github/workflows/ci-scripts.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/48293911027 — dark (conclusion: `failure`), 2026-12-09 11:41 UTC
- Dark since: 2026-12-09 11:41 UTC (first run of the current streak)
- Job / step: `Bats on ubuntu-latest` → `Run the shell contract tests`
- Likely cause: ok 821 WASM test runner should propagate the actual wasm-pack test failure

<details><summary>End of the job log</summary>

```
ok 820 WASM test runner should reject a failing executed POSIX probe rather than only checking the binary exists
ok 821 WASM test runner should propagate the actual wasm-pack test failure
The following warnings were encountered during tests:
BW02: Using flags on `run` requires at least BATS_VERSION=1.5.0. Use `bats_require_minimum_version 1.5.0` to fix this message.
      (from function `bats_warn_minimum_guaranteed_version' in file /home/runner/work/_temp/bats/bats-core-1.14.0/lib/bats-core/warnings.bash, line 32,
       from function `run' in file /home/runner/work/_temp/bats/bats-core-1.14.0/lib/bats-core/test_functions.bash, line 359,
       in test file scripts/tests/bats/benchmark_liteparse.bats, line 26)
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining xberg!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
