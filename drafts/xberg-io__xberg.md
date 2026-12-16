<!-- dark-draft: xberg-io/xberg -->
<!-- draft-state: ready -->
# Upstream issue draft: xberg-io/xberg

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/xberg-io/xberg/issues/new
- **Stars:** 9711 · **Generated:** 2026-12-16T18:33:46.139Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Skipped: upstream already tracking

- CI E2E (`.github/workflows/ci-e2e.yaml`): [issue #4315](https://github.com/xberg-io/xberg/issues/4315) "ci(e2e): nine E2E legs fail on main"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: 5 workflows dark on main ("CI Rust", "CI Integrations", "CI NLI Advisories", +2 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI Rust (`.github/workflows/ci-rust.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/49736996087 — dark (conclusion: `cancelled`), 2026-12-16 06:41 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Job / step: `Rust (ubuntu-24.04-arm)` → `Run tests`
- Likely cause: The job has exceeded the maximum execution time of 6h0m0s

<details><summary>End of the job log</summary>

```
     Running `sccache /home/runner/.rustup/toolchains/1.100.1-aarch64-unknown-linux-gnu/bin/rustc --crate-name security_validators --edition=2024 crates/xberg/tests/security_validators.rs --error-format=json --json=diag…
     Running `sccache /home/runner/.rustup/toolchains/1.100.1-aarch64-unknown-linux-gnu/bin/rustc --crate-name serialization_integration --edition=2024 crates/xberg/tests/serialization_integration.rs --error-format=json…
     Running `sccache /home/runner/.rustup/toolchains/1.100.1-aarch64-unknown-linux-gnu/bin/rustc --crate-name sparse_embedding_preset_live --edition=2024 crates/xberg/tests/sparse_embedding_preset_live.rs --error-forma…
     Running `sccache /home/runner/.rustup/toolchains/1.100.1-aarch64-unknown-linux-gnu/bin/rustc --crate-name split_and_extract --edition=2024 crates/xberg/tests/split_and_extract.rs --error-format=json --json=diagnost…
     Running `sccache /home/runner/.rustup/toolchains/1.100.1-aarch64-unknown-linux-gnu/bin/rustc --crate-name spreadsheet_page_output_pins --edition=2024 crates/xberg/tests/spreadsheet_page_output_pins.rs --error-forma…
     Running `sccache /home/runner/.rustup/toolchains/1.100.1-aarch64-unknown-linux-gnu/bin/rustc --crate-name sqlite_geopackage_extraction --edition=2024 crates/xberg/tests/sqlite_geopackage_extraction.rs --error-forma…
     Running `sccache /home/runner/.rustup/toolchains/1.100.1-aarch64-unknown-linux-gnu/bin/rustc --crate-name standard_inline_binary_outputs_2358 --edition=2024 crates/xberg/tests/standard_inline_binary_outputs_2358.rs…
##[error]The operation was canceled.
```

</details>

### CI Integrations (`.github/workflows/ci-integrations.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/49802346871 — dark (conclusion: `failure`), 2026-12-16 12:59 UTC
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
26 failed, 7 passed in 1.25s
[integrations:ci:test:python-all] ERROR task failed
##[error]Process completed with exit code 1.
```

</details>

### CI NLI Advisories (`.github/workflows/ci-nli-advisories.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/49224057245 — dark (conclusion: `failure`), 2026-12-14 06:03 UTC
- Dark since: 2026-12-14 06:03 UTC (first run of the current streak)
- Job / step: `audit` → `Check current advisories against the leaf lock`
- Likely cause: advisories FAILED, bans ok, licenses ok, sources ok

<details><summary>End of the job log</summary>

```
   │
10 │   { id = "RUSTSEC-2026-0543", reason = "unmaintained only, no safe upgrade; chrono arrives through hf-hub's xet-client and xet-runtime with no maintained drop-in replacement yet." },
   │           ━━━━━━━━━━━━━━━━━             ────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────── ignore reason
   │           │
   │           no crate matched advisory criteria
[nli:audit] ERROR task failed
advisories FAILED, bans ok, licenses ok, sources ok
##[error]Process completed with exit code 1.
```

</details>

### CI Focused PR (`.github/workflows/ci-focused-pr.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/49802346901 — dark (conclusion: `failure`), 2026-12-16 12:59 UTC
- Dark since: 2026-12-16 01:17 UTC (first run of the current streak)
- Job / step: `Word check of the changed formats` → `Read the documents and compare them with the reference`
- Likely cause: CHECKED 3777 documents, 0 noisy, 521 findings, lists in /home/runner/work/_temp/words

<details><summary>End of the job log</summary>

```
LOST vendored/pdfplumber/pdfs/WARN-Report-for-7-1-2015-to-03-25-2016.pdf _ x1
LOST vendored/python-docx/having-images.docx A x2
LOST vendored/unstructured/msg/fake-email-multiple-attachments.msg AK x1
LOST vendored/unstructured/msg/fake-email-multiple-attachments.msg V x2
LOST vendored/unstructured/msg/fake-email-multiple-attachments.msg WL x1
LOST vendored/unstructured/msg/fake-email-multiple-attachments.msg snowflake x1
CHECKED 3777 documents, 0 noisy, 521 findings, lists in /home/runner/work/_temp/words
##[error]Process completed with exit code 1.
```

</details>

### CI Corpus Baseline (`.github/workflows/ci-corpus-baseline.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/49709600616 — dark (conclusion: `failure`), 2026-12-16 03:23 UTC
- Dark since: 2026-12-16 03:23 UTC (first run of the current streak)
- Job / step: `Check shard 1/2` → `Read the documents of shard 1/2 and compare them with the reference`
- Likely cause: CHECKED 1888 documents, 0 noisy, 251 findings, lists in /home/runner/work/_temp/words

<details><summary>End of the job log</summary>

```
LOST pdf/regression_pages/arxiv-2403.02894v1-p2.pdf y x1
LOST vendored/docling/docx/docx_grouped_images.docx ie x1
LOST vendored/docling/docx/docx_grouped_images.docx x x1
LOST vendored/pdfplumber/pdf/WARN-Report-for-7-1-2015-to-03-25-2016.pdf _ x1
LOST vendored/pdfplumber/pdfs/WARN-Report-for-7-1-2015-to-03-25-2016.pdf _ x1
LOST vendored/python-docx/having-images.docx A x2
CHECKED 1888 documents, 0 noisy, 251 findings, lists in /home/runner/work/_temp/words
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining xberg!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
