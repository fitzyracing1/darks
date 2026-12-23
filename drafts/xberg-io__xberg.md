<!-- dark-draft: xberg-io/xberg -->
<!-- draft-state: ready -->
# Upstream issue draft: xberg-io/xberg

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/xberg-io/xberg/issues/new
- **Stars:** 9735 · **Generated:** 2026-12-23T12:39:44.453Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 7 workflows dark on main ("CI Rust", "CI E2E", "CI Integrations", +4 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI Rust (`.github/workflows/ci-rust.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51325711242 — dark (conclusion: `cancelled`), 2026-12-23 11:53 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Job / step: `Rust (windows-latest, static-embeddings link)` → `Build xberg test harness (ocr + static-embeddings, real MSVC link)`
- Likely cause: Canceling since a higher priority waiting request for ci-rust-refs/heads/main exists

<details><summary>End of the job log</summary>

```
   Compiling jotdown v0.10.0
   Compiling hex v0.4.3
   Compiling xberg-child-test v0.0.0 (D:\a\xberg\xberg\crates\xberg\tests\support\child-process)
   Compiling dotenvy v0.15.7
   Compiling memmap2 v0.9.12
   Compiling jpeg-encoder v0.7.1
error: function `cell_token_rows` is never used
##[error]   --> crates\xberg\src\table_core.rs:833:4
```

</details>

### CI E2E (`.github/workflows/ci-e2e.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51325711318 — dark (conclusion: `cancelled`), 2026-12-23 11:53 UTC
- Dark since: 2026-12-04 07:58 UTC (first run of the current streak)
- Job / step: `Build FFI (aarch64-unknown-linux-gnu)` → `Build CLI`
- Likely cause: Canceling since a higher priority waiting request for ci-e2e-refs/heads/main exists

<details><summary>End of the job log</summary>

```
   Compiling hyper-util v0.1.21
   Compiling compression-codecs v0.4.49
   Compiling const-random v0.1.20
   Compiling itertools v0.14.0
   Compiling chacha20 v0.10.2
   Compiling jiff-core v1.1.1
   Compiling static_assertions v1.1.0
##[error]The operation was canceled.
```

</details>

### CI Integrations (`.github/workflows/ci-integrations.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51325711483 — dark (conclusion: `cancelled`), 2026-12-23 11:53 UTC
- Dark since: 2026-12-09 03:39 UTC (first run of the current streak)
- Job / step: `Build local integration bindings` → `Build abi3 Python wheel`
- Likely cause: Canceling since a higher priority waiting request for ci-integrations-refs/heads/main exists

<details><summary>End of the job log</summary>

```
   Compiling lru v0.19.2
   Compiling minijinja v3.1.0
   Compiling org v0.3.1
   Compiling xberg-py v2.0.0 (/home/runner/work/xberg/xberg/crates/xberg-py)
   Compiling jotdown v0.10.0
   Compiling similar v3.2.1
   Compiling pyo3-async-runtimes v0.30.0
##[error]The operation was canceled.
```

</details>

### CI Focused PR (`.github/workflows/ci-focused-pr.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51325711326 — dark (conclusion: `cancelled`), 2026-12-23 11:53 UTC
- Dark since: 2026-12-16 01:17 UTC (first run of the current streak)
- Job / step: `Focused pdf-regression-pages` → `Run exact regression tests`
- Likely cause: run cancelled in job "Focused pdf-regression-pages"

<details><summary>End of the job log</summary>

```
note: Some details are omitted, run with `RUST_BACKTRACE=full` for a verbose backtrace.
failures:
    regression_pages_match_their_markdown_snapshots
test result: FAILED. 27 passed; 1 failed; 0 ignored; 0 measured; 0 filtered out; finished in 58.98s
Finished in 200.09s
[rust:test:focused-pr] ERROR task failed
error: test failed, to rerun pass `-p xberg --test pdf_regression_pages`
##[error]Process completed with exit code 101.
```

</details>

### CI Lint (`.github/workflows/ci-lint.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51325712127 — dark (conclusion: `failure`), 2026-12-23 11:53 UTC
- Dark since: 2026-12-16 22:35 UTC (first run of the current streak)
- Job / step: `validate / Validate (poly)` → `Format check`
- Likely cause: ##[start-action display=Run set -euo pipefail;id=__polylint_polylint.__run_4]

<details><summary>End of the job log</summary>

```
  pass --verbose to list every skipped file, or --format json for the full set
3 files will change.
  5,319 files checked
  1,800 files skipped: 1,799 hash-stamped generated file (pass --fix-generated to format)
                       1 markup_fmt would rewrite template-literal content in a <script> block (https://github.com/g-plane/markup_fmt/issues/280)
  81 files and 50 directories excluded by config
  223 files of unrecognized type not checked
##[error]Process completed with exit code 1.
```

</details>

### CI Scripts (`.github/workflows/ci-scripts.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51324672343 — dark (conclusion: `failure`), 2026-12-23 11:48 UTC
- Dark since: 2026-12-18 21:31 UTC (first run of the current streak)
- Job / step: `Bats on ubuntu-latest` → `Run the shell contract tests`
- Likely cause: ok 856 WASM test runner should propagate the actual wasm-pack test failure

<details><summary>End of the job log</summary>

```
ok 855 WASM test runner should reject a failing executed POSIX probe rather than only checking the binary exists
ok 856 WASM test runner should propagate the actual wasm-pack test failure
The following warnings were encountered during tests:
BW02: Using flags on `run` requires at least BATS_VERSION=1.5.0. Use `bats_require_minimum_version 1.5.0` to fix this message.
      (from function `bats_warn_minimum_guaranteed_version' in file /home/runner/work/_temp/bats/bats-core-1.14.0/lib/bats-core/warnings.bash, line 32,
       from function `run' in file /home/runner/work/_temp/bats/bats-core-1.14.0/lib/bats-core/test_functions.bash, line 359,
       in test file scripts/tests/bats/benchmark_liteparse.bats, line 26)
##[error]Process completed with exit code 1.
```

</details>

### CI Corpus Baseline (`.github/workflows/ci-corpus-baseline.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51237348402 — dark (conclusion: `failure`), 2026-12-23 03:24 UTC
- Dark since: 2026-12-21 03:26 UTC (first run of the current streak)
- Job / step: `Check shard 0/2` → `Read the documents of shard 0/2 and compare them with the reference`
- Likely cause: {"expected_inputs": 1, "actual_ocr_inputs": 1, "expected_tokens": 60, "actual_tokens": 60}

<details><summary>End of the job log</summary>

```
	libpthread.so.0 => /usr/lib/x86_64-linux-gnu/libpthread.so.0 (0x00007f309c7dc000)
/home/runner/work/_temp/tessdata/eng.traineddata: OK
/home/runner/work/_temp/tessdata/osd.traineddata: OK
Reference: run 50575386348, commit ce2d287a808675f76ea884c7376da62c2fc81684
documents on disk: 3903
documents in the reference: 3777
the reference reference was built by tokenizer unrecorded, this checker uses tokenizer 2; its words are not comparable. Run the workflow with `rebaseline` to replace the reference.
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining xberg!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
