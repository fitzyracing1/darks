<!-- dark-draft: xberg-io/xberg -->
<!-- draft-state: ready -->
# Upstream issue draft: xberg-io/xberg

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/xberg-io/xberg/issues/new
- **Stars:** 9720 · **Generated:** 2026-12-19T06:41:04.461Z
- Nothing in this file has been sent anywhere.

## Skipped: upstream already tracking

- CI E2E (`.github/workflows/ci-e2e.yaml`): [issue #4315](https://github.com/xberg-io/xberg/issues/4315) "ci(e2e): nine E2E legs fail on main"
- CI Corpus Baseline (`.github/workflows/ci-corpus-baseline.yaml`): [issue #4479](https://github.com/xberg-io/xberg/issues/4479) "bug(rtf): 1 RTF document loses words", [issue #4478](https://github.com/xberg-io/xberg/issues/4478) "bug(epub): 1 EPUB document loses only OCR noise", [issue #4480](https://github.com/xberg-io/xberg/issues/4480) "bug(msg): 1 MSG document loses words", [issue #4475](https://github.com/xberg-io/xberg/issues/4475) "bug(docx): 4 DOCX documents lose words", [issue #4476](https://github.com/xberg-io/xberg/issues/4476) "bug(tex): 5 TEX documents lose words"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: 5 workflows dark on main ("CI Rust", "CI Integrations", "CI Focused PR", +2 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI Rust (`.github/workflows/ci-rust.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/50392661877 — dark (conclusion: `failure`), 2026-12-18 21:31 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Job / step: `Narrow feature leg (wasm-target, wasm32)` → `cargo check -p xberg --no-default-features --features wasm-target --target wasm32-unknown-unknown`
- Likely cause: function 'images_block_is_set' is never used (crates/xberg/src/image/dpi.rs:177)

<details><summary>End of the job log</summary>

```
   Compiling xberg-tesseract v1.6.0 (/home/runner/work/xberg/xberg/crates/xberg-tesseract)
warning: xberg-tesseract@1.6.0: Patch command failed, will apply programmatic fixups.
warning: xberg-tesseract@1.6.0: wasm32-wasi-clang: warning: argument '--target=wasm32-wasi' is deprecated, use --target=wasm32-wasip1 instead [-Wdeprecated]
warning: xberg-tesseract@1.6.0: wasm32-wasi-clang: warning: argument '--target=wasm32-wasi' is deprecated, use --target=wasm32-wasip1 instead [-Wdeprecated]
warning: xberg-tesseract@1.6.0: wasm32-wasi-clang: warning: argument '--target=wasm32-wasi' is deprecated, use --target=wasm32-wasip1 instead [-Wdeprecated]
warning: xberg-tesseract@1.6.0: wasm32-wasi-clang: warning: argument '--target=wasm32-wasi' is deprecated, use --target=wasm32-wasip1 instead [-Wdeprecated]
error: function `images_block_is_set` is never used
##[error]   --> crates/xberg/src/image/dpi.rs:177:15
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

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/50426913949 — dark (conclusion: `failure`), 2026-12-19 01:41 UTC
- Dark since: 2026-12-16 01:17 UTC (first run of the current streak)
- Job / step: `Word check of the changed formats` → `Read the documents and compare them with the reference`
- Likely cause: READ ok=3756 error=24 timeout=0

<details><summary>End of the job log</summary>

```
	librt.so.1 => /usr/lib/x86_64-linux-gnu/librt.so.1 (0x00007fa01d0bf000)
	libpthread.so.0 => /usr/lib/x86_64-linux-gnu/libpthread.so.0 (0x00007fa01d0ba000)
/home/runner/work/_temp/tessdata/eng.traineddata: OK
/home/runner/work/_temp/tessdata/osd.traineddata: OK
documents on disk: 3907
READ ok=3756 error=24 timeout=0
wordfreq is missing. Run: python3 -m pip install -r scripts/ci/corpus-baseline/python-requirements.txt
##[error]Process completed with exit code 1.
```

</details>

### CI Lint (`.github/workflows/ci-lint.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/50426914311 — dark (conclusion: `failure`), 2026-12-19 01:41 UTC
- Dark since: 2026-12-16 22:35 UTC (first run of the current streak)
- Job / step: `Generated e2e suites freshness` → `Install poly`
- Likely cause: ✗ could not download https://github.com/polylint/polylint/releases/download/v0.36.1/sha256sums.txt — refusing to install an unverified binary

<details><summary>End of the job log</summary>

```
##[start-action display=Run actions/cache@v6;id=__polylint_polylint.cache]
Cache not found for input keys: poly-archive-v0.36.1-Linux-X64
##[end-action id=__polylint_polylint.cache;outcome=success;conclusion=success;duration_ms=225]
##[start-action display=Run set -euo pipefail;id=__polylint_polylint.__run]
✓ Platform: x86_64-unknown-linux-gnu
✓ Installing poly 0.36.1
✗ could not download https://github.com/polylint/polylint/releases/download/v0.36.1/sha256sums.txt — refusing to install an unverified binary
##[error]Process completed with exit code 1.
```

</details>

### CI Scripts (`.github/workflows/ci-scripts.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/50426913911 — dark (conclusion: `failure`), 2026-12-19 01:41 UTC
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
