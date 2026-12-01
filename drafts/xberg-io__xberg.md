<!-- dark-draft: xberg-io/xberg -->
<!-- draft-state: ready -->
# Upstream issue draft: xberg-io/xberg

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/xberg-io/xberg/issues/new
- **Stars:** 9642 · **Generated:** 2026-12-01T18:49:02.622Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 6 workflows dark on main ("CI E2E", "CI Rust", "CI Pdfium Scheduled", +3 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI E2E (`.github/workflows/ci-e2e.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/46673496554 — dark (conclusion: `cancelled`), 2026-12-01 14:58 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Job / step: `E2E (java)` → `Run e2e tests`
- Likely cause: run cancelled in job "E2E (java)"

<details><summary>End of the job log</summary>

```
    18:     0x74eaf7e2a8c1 - <unknown>
    19:     0x74eaf7e2a9d8 - __libc_start_main
    20:     0x58db4a46fa25 - _start
    21:                0x0 - <unknown>
\x1b[1m\x1b[33mwarning\x1b[0m: build failed, waiting for other jobs to finish...
--- stdout ---
[java:e2e] ERROR task failed
##[error]Process completed with exit code 1.
```

</details>

### CI Rust (`.github/workflows/ci-rust.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/46673496694 — dark (conclusion: `cancelled`), 2026-12-01 14:58 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Job / step: `Rust (ubuntu-24.04)` → `Run tests`
- Likely cause: Canceling since a higher priority waiting request for ci-rust-refs/heads/main exists

<details><summary>End of the job log</summary>

```
     Running `sccache /home/runner/.rustup/toolchains/1.100.0-x86_64-unknown-linux-gnu/bin/rustc --crate-name redaction_html_heading_id_2363 --edition=2024 crates/xberg/tests/redaction_html_heading_id_2363.rs --error-fo…
     Running `sccache /home/runner/.rustup/toolchains/1.100.0-x86_64-unknown-linux-gnu/bin/rustc --crate-name rotated_text_repair --edition=2024 crates/xberg/tests/rotated_text_repair.rs --error-format=json --json=diagn…
     Running `sccache /home/runner/.rustup/toolchains/1.100.0-x86_64-unknown-linux-gnu/bin/rustc --crate-name pptx_output_independent_structure --edition=2024 crates/xberg/tests/pptx_output_independent_structure.rs --er…
     Running `sccache /home/runner/.rustup/toolchains/1.100.0-x86_64-unknown-linux-gnu/bin/rustc --crate-name security_validation --edition=2024 crates/xberg/tests/security_validation.rs --error-format=json --json=diagn…
     Running `sccache /home/runner/.rustup/toolchains/1.100.0-x86_64-unknown-linux-gnu/bin/rustc --crate-name qualification_2711_public_corpus --edition=2024 crates/xberg/tests/qualification_2711_public_corpus.rs --erro…
     Running `sccache /home/runner/.rustup/toolchains/1.100.0-x86_64-unknown-linux-gnu/bin/rustc --crate-name strict_parse_fallback --edition=2024 crates/xberg/tests/strict_parse_fallback.rs --error-format=json --json=d…
     Running `sccache /home/runner/.rustup/toolchains/1.100.0-x86_64-unknown-linux-gnu/bin/rustc --crate-name redaction_inline_markup_2361 --edition=2024 crates/xberg/tests/redaction_inline_markup_2361.rs --error-format…
##[error]The operation was canceled.
```

</details>

### CI Pdfium Scheduled (`.github/workflows/ci-pdfium-scheduled.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/46360207440 — dark (conclusion: `failure`), 2026-11-30 05:31 UTC
- Dark since: 2026-11-30 05:31 UTC (first run of the current streak)
- Job / step: `Pinned build (macos-26)` → `Test against the pinned build`
- Likely cause: [pdfium:test] ERROR task failed

<details><summary>End of the job log</summary>

```
  |
  = note: `#[warn(linker_messages)]` on by default
  = note: the `linker_messages` lint ignores `-D warnings`
error: `xberg` (lib test) generated 1 warning
error: warnings are denied by `build.warnings` configuration
Finished in 394.29s
[pdfium:test] ERROR task failed
##[error]Process completed with exit code 101.
```

</details>

### CI Lint (`.github/workflows/ci-lint.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/46673497568 — dark (conclusion: `failure`), 2026-12-01 14:58 UTC
- Dark since: 2026-12-01 06:34 UTC (first run of the current streak)
- Job / step: `validate / Validate (poly)` → `Install system dependencies (libheif for cargo-clippy)`
- Likely cause: Could not find PNG libs.  Use -DENABLE_PNG=OFF to disable PNG support.

<details><summary>End of the job log</summary>

```
-- Found ZLIB: /usr/lib/x86_64-linux-gnu/libz.so (found version "1.3")
CMake Error at cmake/LeptonicaFunc.cmake:29 (message):
-- Could NOT find PNG (missing: PNG_LIBRARY PNG_PNG_INCLUDE_DIR)
-- Configuring incomplete, errors occurred!
  Could not find PNG libs.  Use -DENABLE_PNG=OFF to disable PNG support.
Call Stack (most recent call first):
  CMakeLists.txt:85 (find_and_handle_library)
##[error]Process completed with exit code 1.
```

</details>

### CI Mobile (`.github/workflows/ci-mobile.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/46673496669 — dark (conclusion: `failure`), 2026-12-01 14:58 UTC
- Dark since: 2026-12-01 07:54 UTC (first run of the current streak)
- Job / step: `iOS cargo check (aarch64-apple-ios)` → `cargo check xberg-swift`
- Likely cause: warning: build failed, waiting for other jobs to finish...

<details><summary>End of the job log</summary>

```
     0: __rustc::rust_begin_unwind
     1: core::panicking::panic_fmt
     2: build_script_build::sources::ensure_parser_sources
     3: build_script_build::main
     4: <fn() as core::ops::function::FnOnce<()>>::call_once
  note: Some details are omitted, run with `RUST_BACKTRACE=full` for a verbose backtrace.
warning: build failed, waiting for other jobs to finish...
##[error]Process completed with exit code 101.
```

</details>

### CI Focused PR (`.github/workflows/ci-focused-pr.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/46673496865 — dark (conclusion: `failure`), 2026-12-01 14:58 UTC
- Dark since: 2026-12-01 13:39 UTC (first run of the current streak)
- Job / step: `Focused pdf-ocr` → `Run exact regression tests`
- Likely cause: [rust:test:focused-pr] ERROR task failed

<details><summary>End of the job log</summary>

```
note: Some details are omitted, run with `RUST_BACKTRACE=full` for a verbose backtrace.
failures:
    discarded_noise_2908::discarded_noisy_image_retry_has_no_recovery_claim
test result: FAILED. 0 passed; 1 failed; 0 ignored; 0 measured; 29 filtered out; finished in 0.46s
error: test failed, to rerun pass `-p xberg --test ocr_page_failures`
Finished in 1250.80s
[rust:test:focused-pr] ERROR task failed
##[error]Process completed with exit code 101.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining xberg!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
