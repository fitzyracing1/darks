<!-- dark-draft: xberg-io/xberg -->
<!-- draft-state: ready -->
# Upstream issue draft: xberg-io/xberg

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/xberg-io/xberg/issues/new
- **Stars:** 9700 · **Generated:** 2026-12-14T07:03:35.058Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Skipped: upstream already tracking

- CI E2E (`.github/workflows/ci-e2e.yaml`): [issue #4315](https://github.com/xberg-io/xberg/issues/4315) "ci(e2e): nine E2E legs fail on main"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: 4 workflows dark on main ("CI Rust", "CI Integrations", "CI Focused PR", +1 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI Rust (`.github/workflows/ci-rust.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/49205659673 — dark (conclusion: `cancelled`), 2026-12-14 03:29 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Job / step: `Rust (ubuntu-24.04)` → `Run tests`
- Likely cause: Canceling since a higher priority waiting request for ci-rust-refs/heads/main exists

<details><summary>End of the job log</summary>

```
       Fresh dotenvy v0.15.7
       Fresh xberg-child-test v0.0.0 (/home/runner/work/xberg/xberg/crates/xberg/tests/support/child-process)
   Compiling xberg v1.6.0 (/home/runner/work/xberg/xberg/crates/xberg)
     Running `sccache /home/runner/.rustup/toolchains/1.100.1-x86_64-unknown-linux-gnu/bin/rustc --crate-name issue_797_preset_embedding_regression --edition=2024 crates/xberg/tests/issue_797_preset_embedding_regression…
     Running `sccache /home/runner/.rustup/toolchains/1.100.1-x86_64-unknown-linux-gnu/bin/rustc --crate-name issue_53_pre_rendered_content_roundtrip --edition=2024 crates/xberg/tests/issue_53_pre_rendered_content_round…
     Running `sccache /home/runner/.rustup/toolchains/1.100.1-x86_64-unknown-linux-gnu/bin/rustc --crate-name issue_63_pdf_annotations --edition=2024 crates/xberg/tests/issue_63_pdf_annotations.rs --error-format=json --…
     Running `sccache /home/runner/.rustup/toolchains/1.100.1-x86_64-unknown-linux-gnu/bin/rustc --crate-name issue_69_styled_html_slide_section --edition=2024 crates/xberg/tests/issue_69_styled_html_slide_section.rs --…
##[error]The operation was canceled.
```

</details>

### CI Integrations (`.github/workflows/ci-integrations.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/49205659735 — dark (conclusion: `failure`), 2026-12-14 03:29 UTC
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
26 failed, 7 passed in 1.26s
[integrations:ci:test:python-all] ERROR task failed
##[error]Process completed with exit code 1.
```

</details>

### CI Focused PR (`.github/workflows/ci-focused-pr.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/49216973333 — dark (conclusion: `failure`), 2026-12-14 05:06 UTC
- Dark since: 2026-12-14 05:06 UTC (first run of the current streak)
- Job / step: `Focused pdf-regression-pages` → `Run exact regression tests`
- Likely cause: [rust:test:focused-pr] ERROR task failed

<details><summary>End of the job log</summary>

```
note: Some details are omitted, run with `RUST_BACKTRACE=full` for a verbose backtrace.
failures:
    regression_pages_match_their_markdown_snapshots
test result: FAILED. 26 passed; 1 failed; 0 ignored; 0 measured; 0 filtered out; finished in 5.18s
error: test failed, to rerun pass `-p xberg --test pdf_regression_pages`
Finished in 113.37s
[rust:test:focused-pr] ERROR task failed
##[error]Process completed with exit code 101.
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

If this is already known or expected, feel free to close. Thanks for maintaining xberg!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
