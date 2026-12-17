<!-- dark-draft: xberg-io/xberg -->
<!-- draft-state: ready -->
# Upstream issue draft: xberg-io/xberg

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/xberg-io/xberg/issues/new
- **Stars:** 9716 · **Generated:** 2026-12-17T12:38:58.365Z
- Nothing in this file has been sent anywhere.

## Skipped: upstream already tracking

- CI E2E (`.github/workflows/ci-e2e.yaml`): [issue #4315](https://github.com/xberg-io/xberg/issues/4315) "ci(e2e): nine E2E legs fail on main"
- CI Corpus Baseline (`.github/workflows/ci-corpus-baseline.yaml`): [issue #4479](https://github.com/xberg-io/xberg/issues/4479) "bug(rtf): 1 document loses words since 965ac5e", [issue #4478](https://github.com/xberg-io/xberg/issues/4478) "bug(epub): 1 document loses words since 965ac5e", [issue #4480](https://github.com/xberg-io/xberg/issues/4480) "bug(msg): 1 document loses words since 965ac5e", [issue #4476](https://github.com/xberg-io/xberg/issues/4476) "bug(tex): 5 documents lose words since 965ac5e", [issue #4475](https://github.com/xberg-io/xberg/issues/4475) "bug(docx): 5 documents lose words since 965ac5e"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: 4 workflows dark on main ("CI Rust", "CI Integrations", "CI Focused PR", +1 more)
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

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/50007052557 — dark (conclusion: `failure`), 2026-12-17 08:08 UTC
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
26 failed, 7 passed in 1.59s
[integrations:ci:test:python-all] ERROR task failed
##[error]Process completed with exit code 1.
```

</details>

### CI Focused PR (`.github/workflows/ci-focused-pr.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/50007052503 — dark (conclusion: `failure`), 2026-12-17 08:08 UTC
- Dark since: 2026-12-16 01:17 UTC (first run of the current streak)
- Job / step: `Word check of the changed formats` → `Read the documents and compare them with the reference`
- Likely cause: CHECKED 3777 documents, 0 noisy, 545 findings, lists in /home/runner/work/_temp/words

<details><summary>End of the job log</summary>

```
LOST vendored/pdfplumber/pdf/WARN-Report-for-7-1-2015-to-03-25-2016.pdf _ x1
LOST vendored/pdfplumber/pdfs/WARN-Report-for-7-1-2015-to-03-25-2016.pdf _ x1
LOST vendored/unstructured/msg/fake-email-multiple-attachments.msg AK x1
LOST vendored/unstructured/msg/fake-email-multiple-attachments.msg V x2
LOST vendored/unstructured/msg/fake-email-multiple-attachments.msg WL x1
LOST vendored/unstructured/msg/fake-email-multiple-attachments.msg snowflake x1
CHECKED 3777 documents, 0 noisy, 545 findings, lists in /home/runner/work/_temp/words
##[error]Process completed with exit code 1.
```

</details>

### CI Lint (`.github/workflows/ci-lint.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/50007053009 — dark (conclusion: `failure`), 2026-12-17 08:08 UTC
- Dark since: 2026-12-16 22:35 UTC (first run of the current streak)
- Job / step: `validate / Validate (poly)` → `Lint`
- Likely cause: warning: build failed, waiting for other jobs to finish...

<details><summary>End of the job log</summary>

```
      For more information about this error, try `rustc --explain E0308`.
      error: could not compile `xberg` (lib test) due to 1 previous error
      warning: build failed, waiting for other jobs to finish...
  ✓ checkstyle
  ✓ credo
  ✓ golangci-lint
  ✓ pyrefly
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining xberg!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
