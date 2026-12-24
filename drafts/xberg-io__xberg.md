<!-- dark-draft: xberg-io/xberg -->
<!-- draft-state: ready -->
# Upstream issue draft: xberg-io/xberg

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/xberg-io/xberg/issues/new
- **Stars:** 9736 · **Generated:** 2026-12-24T12:38:57.998Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 7 workflows dark on main ("CI Rust", "CI E2E", "CI Integrations", +4 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI Rust (`.github/workflows/ci-rust.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51579824655 — dark (conclusion: `cancelled`), 2026-12-24 11:55 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Job / step: `Rust tract-only (no-ORT)` → `Run ./.github/actions/qualify-ocr-orientation`
- Likely cause: run cancelled in job "Rust tract-only (no-ORT)"

<details><summary>End of the job log</summary>

```
    implicit_detached_pdf_ocr_scales_recovered_table_to_page
    implicit_pdf_ocr_keeps_its_original_warning_when_no_orientation_model_is_available
    implicit_pdf_ocr_recovers_a_low_confidence_rotated_page
    implicit_pdf_ocr_recovers_the_complete_rotated_table
    implicit_upright_pdf_ocr_preserves_text_confidence_and_geometry
test result: FAILED. 3 passed; 5 failed; 0 ignored; 0 measured; 2 filtered out; finished in 91.79s
error: test failed, to rerun pass `-p xberg --test ocr_auto_rotate`
##[error]Process completed with exit code 101.
```

</details>

### CI E2E (`.github/workflows/ci-e2e.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51579824687 — dark (conclusion: `cancelled`), 2026-12-24 11:55 UTC
- Dark since: 2026-12-04 07:58 UTC (first run of the current streak)
- Job / step: `Build FFI (x86_64-unknown-linux-gnu)` → `Build FFI library`
- Likely cause: Canceling since a higher priority waiting request for ci-e2e-refs/heads/main exists

<details><summary>End of the job log</summary>

```
     Running `CARGO=/home/runner/.rustup/toolchains/1.100.1-x86_64-unknown-linux-gnu/bin/cargo CARGO_CRATE_NAME=memmap2 CARGO_MANIFEST_DIR=/home/runner/.cargo/registry/src/index.crates.io-1949cf8c6b5b557f/memmap2-0.9.12…
   Compiling minijinja v3.1.0
     Running `CARGO=/home/runner/.rustup/toolchains/1.100.1-x86_64-unknown-linux-gnu/bin/cargo CARGO_CRATE_NAME=minijinja CARGO_MANIFEST_DIR=/home/runner/.cargo/registry/src/index.crates.io-1949cf8c6b5b557f/minijinja-3.…
   Compiling similar v3.2.1
     Running `CARGO=/home/runner/.rustup/toolchains/1.100.1-x86_64-unknown-linux-gnu/bin/cargo CARGO_CRATE_NAME=similar CARGO_MANIFEST_DIR=/home/runner/.cargo/registry/src/index.crates.io-1949cf8c6b5b557f/similar-3.2.1 …
   Compiling jotdown v0.10.0
     Running `CARGO=/home/runner/.rustup/toolchains/1.100.1-x86_64-unknown-linux-gnu/bin/cargo CARGO_CRATE_NAME=jotdown CARGO_MANIFEST_DIR=/home/runner/.cargo/registry/src/index.crates.io-1949cf8c6b5b557f/jotdown-0.10.0…
##[error]The operation was canceled.
```

</details>

### CI Integrations (`.github/workflows/ci-integrations.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51579824612 — dark (conclusion: `cancelled`), 2026-12-24 11:55 UTC
- Dark since: 2026-12-09 03:39 UTC (first run of the current streak)
- Job / step: `Build local integration bindings` → `Build abi3 Python wheel`
- Likely cause: Canceling since a higher priority waiting request for ci-integrations-refs/heads/main exists

<details><summary>End of the job log</summary>

```
   Compiling lru v0.19.2
   Compiling xberg-py v2.0.0 (/home/runner/work/xberg/xberg/crates/xberg-py)
   Compiling jotdown v0.10.0
   Compiling similar v3.2.1
   Compiling minijinja v3.1.0
   Compiling org v0.3.1
   Compiling pyo3-async-runtimes v0.30.0
##[error]The operation was canceled.
```

</details>

### CI Focused PR (`.github/workflows/ci-focused-pr.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51579824515 — dark (conclusion: `cancelled`), 2026-12-24 11:55 UTC
- Dark since: 2026-12-16 01:17 UTC (first run of the current streak)
- Job / step: `Focused pdf-direct-rgb-budget` → `Run exact regression tests`
- Likely cause: run cancelled in job "Focused pdf-direct-rgb-budget"

<details><summary>End of the job log</summary>

```
failures:
    layout_raster_prefers_the_dpi_floor_to_omitting_an_image
    ocr_does_not_read_a_layout_raster_that_omitted_the_page_image
test result: FAILED. 7 passed; 2 failed; 0 ignored; 0 measured; 0 filtered out; finished in 30.38s
error: test failed, to rerun pass `-p xberg --test pdf_direct_rgb_budget_recovery`
Finished in 357.21s
[rust:test:focused-pr] ERROR task failed
##[error]Process completed with exit code 101.
```

</details>

### CI Lint (`.github/workflows/ci-lint.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51579825250 — dark (conclusion: `failure`), 2026-12-24 11:55 UTC
- Dark since: 2026-12-16 22:35 UTC (first run of the current streak)
- Job / step: `Docs snippets gate` → `Run docs snippets gate`
- Likely cause: [docs:snippets:all] ERROR task failed

<details><summary>End of the job log</summary>

```
 WARN snippet audit: docs-site/src/content/docs/reference/api-rust.md:37998 (UnrecognizedFenceLanguage) fenced code language `compile_fail,E0004` names no binding target and is not a recognized display tag; it will not …
 WARN snippet audit: docs-site/src/content/docs/reference/api-swift.md:9906 (UnrecognizedFenceLanguage) fenced code language `compile_fail,E0004` names no binding target and is not a recognized display tag; it will not …
 WARN snippet audit: docs-site/src/content/docs/reference/api-typescript.md:10216 (UnrecognizedFenceLanguage) fenced code language `compile_fail,E0004` names no binding target and is not a recognized display tag; it wil…
 WARN snippet audit: docs-site/src/content/docs/reference/api-wasm.md:9567 (UnrecognizedFenceLanguage) fenced code language `compile_fail,E0004` names no binding target and is not a recognized display tag; it will not b…
 WARN snippet audit: docs-site/src/content/docs/reference/api-zig.md:10075 (UnrecognizedFenceLanguage) fenced code language `compile_fail,E0004` names no binding target and is not a recognized display tag; it will not b…
 WARN snippet audit: docs-site/src/content/docs/reference/errors.md:56 (UnrecognizedFenceLanguage) fenced code language `compile_fail,E0004` names no binding target and is not a recognized display tag; it will not be va…
[docs:snippets:all] ERROR task failed
##[error]Process completed with exit code 1.
```

</details>

### CI Scripts (`.github/workflows/ci-scripts.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51435957079 — dark (conclusion: `failure`), 2026-12-23 20:54 UTC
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

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51500182070 — dark (conclusion: `failure`), 2026-12-24 03:25 UTC
- Dark since: 2026-12-24 03:25 UTC (first run of the current streak)
- Job / step: `Build the CLI` → `Build the release CLI`
- Likely cause: function 'table_paragraph_from_grpprl' is never used (crates/xberg/src/extraction/doc/papx.rs:159)

<details><summary>End of the job log</summary>

```
   Compiling org v0.3.1
   Compiling xberg-cli v2.0.0 (/home/runner/work/xberg/xberg/crates/xberg-cli)
   Compiling jotdown v0.10.0
   Compiling similar v3.2.1
   Compiling minijinja v3.1.0
   Compiling clap_complete v4.6.12
error: function `list_binding_from_grpprl` is never used
##[error]   --> crates/xberg/src/extraction/doc/papx.rs:153:15
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining xberg!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
