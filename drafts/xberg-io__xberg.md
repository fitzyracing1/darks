<!-- dark-draft: xberg-io/xberg -->
<!-- draft-state: ready -->
# Upstream issue draft: xberg-io/xberg

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/xberg-io/xberg/issues/new
- **Stars:** 9695 · **Generated:** 2026-12-13T01:05:14.097Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("CI Rust", "CI E2E", "CI Integrations")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI Rust (`.github/workflows/ci-rust.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/49000681649 — dark (conclusion: `failure`), 2026-12-12 16:57 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Job / step: `Rust (ubuntu-24.04-arm)` → `Run tests`
- Likely cause: The operation was canceled.

<details><summary>End of the job log</summary>

```
     Running `sccache /home/runner/.rustup/toolchains/1.100.1-aarch64-unknown-linux-gnu/bin/rustc --crate-name xberg_tesseract --edition=2024 crates/xberg-tesseract/src/lib.rs --error-format=json --json=diagnostic-rende…
     Running `/home/runner/work/xberg/xberg/target/debug/build/xberg/592a21e02db42bf0/out/build_script_build`
     Running `sccache /home/runner/.rustup/toolchains/1.100.1-aarch64-unknown-linux-gnu/bin/rustc --crate-name xberg --edition=2024 crates/xberg/src/lib.rs --error-format=json --json=diagnostic-rendered-ansi,artifacts,f…
     Running `sccache /home/runner/.rustup/toolchains/1.100.1-aarch64-unknown-linux-gnu/bin/rustc --crate-name xberg --edition=2024 crates/xberg/src/lib.rs --error-format=json --json=diagnostic-rendered-ansi,artifacts,f…
     Running `sccache /home/runner/.rustup/toolchains/1.100.1-aarch64-unknown-linux-gnu/bin/rustc --crate-name chunking_scaling --edition=2024 crates/xberg/benches/chunking_scaling.rs --error-format=json --json=diagnost…
     Running `sccache /home/runner/.rustup/toolchains/1.100.1-aarch64-unknown-linux-gnu/bin/rustc --crate-name concurrency_scaling --edition=2024 crates/xberg/benches/concurrency_scaling.rs --error-format=json --json=di…
     Running `sccache /home/runner/.rustup/toolchains/1.100.1-aarch64-unknown-linux-gnu/bin/rustc --crate-name engine_noop_cache_batch --edition=2024 crates/xberg/benches/engine_noop_cache_batch.rs --error-format=json -…
##[error]The runner has received a shutdown signal. This can happen when the runner service is stopped, or a manually started runner is canceled.
```

</details>

### CI E2E (`.github/workflows/ci-e2e.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/49000681667 — dark (conclusion: `failure`), 2026-12-12 16:57 UTC
- Dark since: 2026-12-04 07:58 UTC (first run of the current streak)
- Job / step: `E2E (go)` → `Run e2e tests`
- Likely cause: [go:e2e] ERROR task failed

<details><summary>End of the job log</summary>

```
[go] 		have Process(xberg.ExtractedDocument, xberg.ExtractionConfig) error
[go] 		want Process(*xberg.ExtractedDocument, xberg.ExtractionConfig) error
[go] FAIL	github.com/xberg-io/xberg/packages/go/e2e [build failed]
[go] FAIL
ERROR test failed: go — Command failed: cd e2e/go && go test ./... -count=1 (env: LD_LIBRARY_PATH, CRAWLBERG_ALLOW_PRIVATE_NETWORK, RUST_MIN_STACK)
ERROR Command failed: cd e2e/go && go test ./... -count=1 (env: LD_LIBRARY_PATH, CRAWLBERG_ALLOW_PRIVATE_NETWORK, RUST_MIN_STACK)
[go:e2e] ERROR task failed
##[error]Process completed with exit code 1.
```

</details>

### CI Integrations (`.github/workflows/ci-integrations.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/49000681684 — dark (conclusion: `failure`), 2026-12-12 16:57 UTC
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
26 failed, 7 passed in 1.43s
[integrations:ci:test:python-all] ERROR task failed
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining xberg!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
