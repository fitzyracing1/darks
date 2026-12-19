<!-- dark-draft: xberg-io/xberg -->
<!-- draft-state: ready -->
# Upstream issue draft: xberg-io/xberg

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/xberg-io/xberg/issues/new
- **Stars:** 9721 · **Generated:** 2026-12-19T18:34:09.980Z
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

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/50492378821 — dark (conclusion: `failure`), 2026-12-19 13:20 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Job / step: `Rust tract-only (no-ORT)` → `Run ./.github/actions/qualify-ocr-orientation`
- Likely cause: [rust:test:khmer-number-recovery] ERROR task failed

<details><summary>End of the job log</summary>

```
   6: <pdf_khmer_number_2408::deskewed_primary_does_not_promote_a_number_in_the_original_source_frame::{closure#0} as core::ops::function::FnOnce<()>>::call_once
note: Some details are omitted, run with `RUST_BACKTRACE=full` for a verbose backtrace.
failures:
    deskewed_primary_does_not_promote_a_number_in_the_original_source_frame
test result: FAILED. 12 passed; 1 failed; 0 ignored; 0 measured; 2 filtered out; finished in 442.52s
error: test failed, to rerun pass `-p xberg --test pdf_khmer_number_2408`
[rust:test:khmer-number-recovery] ERROR task failed
##[error]Process completed with exit code 101.
```

</details>

### CI Integrations (`.github/workflows/ci-integrations.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/50492378852 — dark (conclusion: `failure`), 2026-12-19 13:20 UTC
- Dark since: 2026-12-09 03:39 UTC (first run of the current streak)
- Job / step: `Python (py3.11.18)` → `Test integrations against local Xberg wheel`
- Likely cause: [integrations:ci:test:python-all] ERROR task failed

<details><summary>End of the job log</summary>

```
Using CPython 3.11.18 interpreter at: /home/runner/.local/share/mise/installs/python/3.11.18/bin/python3
Creating virtual environment at: .venv
Resolving despite existing lockfile due to change in pre-release mode: `if-necessary` vs. `allow`
error: No solution found when resolving dependencies for split (markers: python_full_version >= '3.15' and platform_python_implementation != 'PyPy' and sys_platform == 'win32')
  cause: your project depends on xberg<2 and xberg>=2.0.0, which are incompatible
hint: While the active Python version is 3.11, the resolution failed for other Python versions supported by your project. Consider limiting your project's supported Python versions using `requires-python`.
[integrations:ci:test:python-all] ERROR task failed
##[error]Process completed with exit code 1.
```

</details>

### CI Focused PR (`.github/workflows/ci-focused-pr.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/50492378644 — dark (conclusion: `failure`), 2026-12-19 13:20 UTC
- Dark since: 2026-12-16 01:17 UTC (first run of the current streak)
- Job / step: `Word check of the changed formats` → `Read the documents and compare them with the reference`
- Likely cause: CHECKED 3777 documents, 0 noisy, 3773 findings, lists in /home/runner/work/_temp/words

<details><summary>End of the job log</summary>

```
LOST vendored/pdfplumber/pdf/issue-192-example.pdf wabbaAgbabaA x1
LOST vendored/pdfplumber/pdfs/WARN-Report-for-7-1-2015-to-03-25-2016.pdf _ x1
LOST vendored/unstructured/msg/fake-email-multiple-attachments.msg AK x1
LOST vendored/unstructured/msg/fake-email-multiple-attachments.msg V x2
LOST vendored/unstructured/msg/fake-email-multiple-attachments.msg WL x1
LOST vendored/unstructured/msg/fake-email-multiple-attachments.msg snowflake x1
CHECKED 3777 documents, 0 noisy, 3773 findings, lists in /home/runner/work/_temp/words
##[error]Process completed with exit code 1.
```

</details>

### CI Lint (`.github/workflows/ci-lint.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/50494481611 — dark (conclusion: `failure`), 2026-12-19 13:42 UTC
- Dark since: 2026-12-16 22:35 UTC (first run of the current streak)
- Job / step: `Benchmark script regressions` → `Enforce main-only CI`
- Likely cause: [ci:verify:main-only] ERROR task failed

<details><summary>End of the job log</summary>

```
    assert self.wiring_problems(load_workflow()) == []
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
AssertionError
----------------------------------------------------------------------
Ran 68 tests in 120.201s
FAILED (failures=4)
[ci:verify:main-only] ERROR task failed
##[error]Process completed with exit code 1.
```

</details>

### CI Scripts (`.github/workflows/ci-scripts.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/50490681993 — dark (conclusion: `failure`), 2026-12-19 13:03 UTC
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
