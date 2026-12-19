<!-- dark-draft: xberg-io/xberg -->
<!-- draft-state: ready -->
# Upstream issue draft: xberg-io/xberg

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/xberg-io/xberg/issues/new
- **Stars:** 9722 · **Generated:** 2026-12-19T00:47:18.152Z
- Nothing in this file has been sent anywhere.

## Skipped: upstream already tracking

- CI E2E (`.github/workflows/ci-e2e.yaml`): [issue #4315](https://github.com/xberg-io/xberg/issues/4315) "ci(e2e): nine E2E legs fail on main"
- CI Corpus Baseline (`.github/workflows/ci-corpus-baseline.yaml`): [issue #4479](https://github.com/xberg-io/xberg/issues/4479) "bug(rtf): 1 RTF document loses words", [issue #4478](https://github.com/xberg-io/xberg/issues/4478) "bug(epub): 1 EPUB document loses only OCR noise", [issue #4480](https://github.com/xberg-io/xberg/issues/4480) "bug(msg): 1 MSG document loses words", [issue #4476](https://github.com/xberg-io/xberg/issues/4476) "bug(tex): 5 TEX documents lose words", [issue #4475](https://github.com/xberg-io/xberg/issues/4475) "bug(docx): 4 DOCX documents lose words"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: 5 workflows dark on main ("CI Rust", "CI Integrations", "CI Focused PR", +2 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI Rust (`.github/workflows/ci-rust.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/50007052432 — dark (conclusion: `failure`), 2026-12-17 08:08 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Job / step: `Rust (ubuntu-24.04-arm)` → `Run clippy`
- Likely cause: mismatched types (crates/xberg/src/extractors/pdf/layout_runner.rs:3559)

<details><summary>End of the job log</summary>

```
   Compiling swift-bridge-macro v0.1.59
   Compiling wasm-bindgen-test-macro v0.3.80
    Checking wasm-bindgen-test-shared v0.2.130
    Checking swift-bridge v0.1.59
    Checking wasm-bindgen-test v0.3.80
    Checking xberg-jni v1.6.0 (/home/runner/work/xberg/xberg/crates/xberg-jni)
error[E0308]: mismatched types
##[error]    --> crates/xberg/src/extractors/pdf/layout_runner.rs:3559:17
```

</details>

### CI Integrations (`.github/workflows/ci-integrations.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/50392661968 — dark (conclusion: `failure`), 2026-12-18 21:31 UTC
- Dark since: 2026-12-09 03:39 UTC (first run of the current streak)
- Job / step: `Python (py3.11.18)` → `Test integrations against local Xberg wheel`
- Likely cause: [integrations:ci:test:python-all] ERROR task failed

<details><summary>End of the job log</summary>

```
FAILED tests/test_pipeline.py::test_to_documents_single_string_returns_flat_list - AttributeError: 'NoneType' object has no attribute 'copy'
FAILED tests/test_pipeline.py::test_ato_documents_matches_sync - AttributeError: 'NoneType' object has no attribute 'copy'
FAILED tests/test_pipeline.py::test_more_than_one_group_preserves_input_order - AttributeError: 'NoneType' object has no attribute 'copy'
FAILED tests/test_pipeline.py::test_to_documents_more_than_one_group_preserves_input_order - AttributeError: 'NoneType' object has no attribute 'copy'
FAILED tests/test_pipeline.py::test_error_in_second_group_reports_index_in_full_input_list - AttributeError: 'NoneType' object has no attribute 'copy'
26 failed, 7 passed in 0.98s
[integrations:ci:test:python-all] ERROR task failed
##[error]Process completed with exit code 1.
```

</details>

### CI Focused PR (`.github/workflows/ci-focused-pr.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/50392661862 — dark (conclusion: `failure`), 2026-12-18 21:31 UTC
- Dark since: 2026-12-16 01:17 UTC (first run of the current streak)
- Job / step: `Word check of the changed formats` → `Read the documents and compare them with the reference`
- Likely cause: READ ok=3756 error=24 timeout=0

<details><summary>End of the job log</summary>

```
	librt.so.1 => /usr/lib/x86_64-linux-gnu/librt.so.1 (0x00007efe516de000)
	libpthread.so.0 => /usr/lib/x86_64-linux-gnu/libpthread.so.0 (0x00007efe516d9000)
/home/runner/work/_temp/tessdata/eng.traineddata: OK
/home/runner/work/_temp/tessdata/osd.traineddata: OK
documents on disk: 3907
READ ok=3756 error=24 timeout=0
wordfreq is missing. Run: python3 -m pip install -r scripts/ci/corpus-baseline/python-requirements.txt
##[error]Process completed with exit code 1.
```

</details>

### CI Lint (`.github/workflows/ci-lint.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/50392663213 — dark (conclusion: `failure`), 2026-12-18 21:31 UTC
- Dark since: 2026-12-16 22:35 UTC (first run of the current streak)
- Job / step: `validate / Validate (poly)` → `Format check`
- Likely cause: ##[start-action display=Run set -euo pipefail;id=__polylint_polylint.__run_4]

<details><summary>End of the job log</summary>

```
  pass --verbose to list every skipped file, or --format json for the full set
2 files will change.
  5,091 files checked
  1,756 files skipped: 1,755 hash-stamped generated file (pass --fix-generated to format)
                       1 markup_fmt would rewrite template-literal content in a <script> block (https://github.com/g-plane/markup_fmt/issues/280)
  81 files and 50 directories excluded by config
  222 files of unrecognized type not checked
##[error]Process completed with exit code 1.
```

</details>

### CI Scripts (`.github/workflows/ci-scripts.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/50392661947 — dark (conclusion: `failure`), 2026-12-18 21:31 UTC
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

If this is already known or expected, feel free to close. Thanks for maintaining xberg!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
