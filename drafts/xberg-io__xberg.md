<!-- dark-draft: xberg-io/xberg -->
<!-- draft-state: ready -->
# Upstream issue draft: xberg-io/xberg

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/xberg-io/xberg/issues/new
- **Stars:** 9729 · **Generated:** 2026-12-22T06:43:13.671Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 9 workflows dark on main ("CI Rust", "CI E2E", "CI Integrations", +6 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI Rust (`.github/workflows/ci-rust.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/50823779890 — dark (conclusion: `failure`), 2026-12-21 14:35 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Job / step: `Rust (windows-latest, static-embeddings link)` → `Build xberg test harness (ocr + static-embeddings, real MSVC link)`
- Likely cause: function 'reconstruct_table_with_columns_for_ledger' is never used (crates/xberg/src/table_core.rs:1310)

<details><summary>End of the job log</summary>

```
   Compiling dotenvy v0.15.7
   Compiling memmap2 v0.9.12
   Compiling jotdown v0.10.0
   Compiling xberg-child-test v0.0.0 (D:\a\xberg\xberg\crates\xberg\tests\support\child-process)
   Compiling jpeg-encoder v0.7.1
   Compiling hex v0.4.3
error: function `cell_token_rows` is never used
##[error]   --> crates\xberg\src\table_core.rs:833:4
```

</details>

### CI E2E (`.github/workflows/ci-e2e.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/50880704376 — dark (conclusion: `failure`), 2026-12-21 19:28 UTC
- Dark since: 2026-12-04 07:58 UTC (first run of the current streak)
- Job / step: `Build FFI (x86_64-unknown-linux-gnu)` → `Build FFI library`
- Likely cause: associated function 'new' is never used (crates/xberg/src/paddle_ocr/backend.rs:245)

<details><summary>End of the job log</summary>

```
' CARGO_PKG_HOMEPAGE='https://github.com/rapidfuzz/strsim-rs' CARGO_PKG_LICENSE=MIT CARGO_PKG_LICENSE_FILE='' CARGO_PKG_NAME=strsim CARGO_PKG_README=README.md CARGO_PKG_REPOSITORY='https://github.com/rapidfuzz/strsim-rs…
     Running `CARGO=/home/runner/.rustup/toolchains/1.100.1-x86_64-unknown-linux-gnu/bin/cargo CARGO_CRATE_NAME=xberg CARGO_MANIFEST_DIR=/home/runner/work/xberg/xberg/crates/xberg CARGO_MANIFEST_PATH=/home/runner/work/x…
     Running `CARGO=/home/runner/.rustup/toolchains/1.100.1-x86_64-unknown-linux-gnu/bin/cargo CARGO_CFG_FEATURE=analysis,api,api-types,archives,auto-rotate,auto-rotate-types,captioning,chunking,chunking-tokenizers,clas…
[xberg-ffi 2.0.0] cargo:rerun-if-changed=src
[xberg-ffi 2.0.0] cargo:rerun-if-changed=cbindgen.toml
[xberg-ffi 2.0.0] cargo:rerun-if-env-changed=ALEF_EXPORT_GENERATED_HEADERS
error: associated function `new` is never used
##[error]   --> crates/xberg/src/paddle_ocr/backend.rs:245:8
```

</details>

### CI Integrations (`.github/workflows/ci-integrations.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/50823779993 — dark (conclusion: `failure`), 2026-12-21 14:35 UTC
- Dark since: 2026-12-09 03:39 UTC (first run of the current streak)
- Job / step: `Build local integration bindings` → `Build abi3 Python wheel`
- Likely cause: associated function 'new' is never used (crates/xberg/src/paddle_ocr/backend.rs:245)

<details><summary>End of the job log</summary>

```
   Compiling minijinja v3.1.0
   Compiling xberg-py v2.0.0 (/home/runner/work/xberg/xberg/crates/xberg-py)
   Compiling org v0.3.1
   Compiling jotdown v0.10.0
   Compiling similar v3.2.1
   Compiling pyo3-async-runtimes v0.30.0
error: associated function `new` is never used
##[error]   --> crates/xberg/src/paddle_ocr/backend.rs:245:8
```

</details>

### CI Focused PR (`.github/workflows/ci-focused-pr.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/50880704268 — dark (conclusion: `failure`), 2026-12-21 19:28 UTC
- Dark since: 2026-12-16 01:17 UTC (first run of the current streak)
- Job / step: `Word check of the changed formats` → `Build the release CLI`
- Likely cause: associated function 'new' is never used (crates/xberg/src/paddle_ocr/backend.rs:245)

<details><summary>End of the job log</summary>

```
   Compiling jotdown v0.10.0
   Compiling xberg-cli v2.0.0 (/home/runner/work/xberg/xberg/crates/xberg-cli)
   Compiling similar v3.2.1
   Compiling minijinja v3.1.0
   Compiling org v0.3.1
   Compiling clap_complete v4.6.12
error: associated function `new` is never used
##[error]   --> crates/xberg/src/paddle_ocr/backend.rs:245:8
```

</details>

### CI Lint (`.github/workflows/ci-lint.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/50880704919 — dark (conclusion: `failure`), 2026-12-21 19:28 UTC
- Dark since: 2026-12-16 22:35 UTC (first run of the current streak)
- Job / step: `Docs snippets gate` → `Run docs snippets gate`
- Likely cause: [docs:snippets:all] ERROR task failed

<details><summary>End of the job log</summary>

```
 WARN snippet audit: docs-site/src/content/docs/reference/api-rust.md:37905 (UnrecognizedFenceLanguage) fenced code language `compile_fail,E0004` names no binding target and is not a recognized display tag; it will not …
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

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/50823779904 — dark (conclusion: `failure`), 2026-12-21 14:35 UTC
- Dark since: 2026-12-18 21:31 UTC (first run of the current streak)
- Job / step: `Bats on macos-26` → `Run the shell contract tests`
- Likely cause: ok 856 WASM test runner should propagate the actual wasm-pack test failure

<details><summary>End of the job log</summary>

```
ok 855 WASM test runner should reject a failing executed POSIX probe rather than only checking the binary exists
ok 856 WASM test runner should propagate the actual wasm-pack test failure
The following warnings were encountered during tests:
BW02: Using flags on `run` requires at least BATS_VERSION=1.5.0. Use `bats_require_minimum_version 1.5.0` to fix this message.
      (from function `bats_warn_minimum_guaranteed_version' in file /Users/runner/work/_temp/bats/bats-core-1.14.0/lib/bats-core/warnings.bash, line 32,
       from function `run' in file /Users/runner/work/_temp/bats/bats-core-1.14.0/lib/bats-core/test_functions.bash, line 359,
       in test file scripts/tests/bats/benchmark_liteparse.bats, line 26)
##[error]Process completed with exit code 1.
```

</details>

### CI Corpus Baseline (`.github/workflows/ci-corpus-baseline.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/50962794612 — dark (conclusion: `failure`), 2026-12-22 03:24 UTC
- Dark since: 2026-12-21 03:26 UTC (first run of the current streak)
- Job / step: `Build the CLI` → `Build the release CLI`
- Likely cause: associated function 'new' is never used (crates/xberg/src/paddle_ocr/backend.rs:245)

<details><summary>End of the job log</summary>

```
   Compiling minijinja v3.1.0
   Compiling org v0.3.1
   Compiling xberg-cli v2.0.0 (/home/runner/work/xberg/xberg/crates/xberg-cli)
   Compiling similar v3.2.1
   Compiling jotdown v0.10.0
   Compiling clap_complete v4.6.12
error: associated function `new` is never used
##[error]   --> crates/xberg/src/paddle_ocr/backend.rs:245:8
```

</details>

### CI Pdfium Scheduled (`.github/workflows/ci-pdfium-scheduled.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/50735699413 — dark (conclusion: `failure`), 2026-12-21 05:30 UTC
- Dark since: 2026-12-21 05:30 UTC (first run of the current streak)
- Job / step: `Pinned build (ubuntu-latest)` → `Test against the pinned build`
- Likely cause: function 'normalize_page_content' is never used (crates/xberg/src/core/pipeline/features.rs:70)

<details><summary>End of the job log</summary>

```
   Compiling pastey v0.2.3
   Compiling hex v0.4.3
   Compiling jotdown v0.10.0
   Compiling jpeg-encoder v0.7.1
   Compiling dotenvy v0.15.7
   Compiling xberg-child-test v0.0.0 (/home/runner/work/xberg/xberg/crates/xberg/tests/support/child-process)
error: unused import: `super::*`
##[error] --> crates/xberg/src/pdf/structure/pipeline/tests/table_model_parallelism.rs:1:5
```

</details>

### CI Newest Dependencies (`.github/workflows/ci-newest-deps.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/50974601444 — dark (conclusion: `failure`), 2026-12-22 04:44 UTC
- Dark since: 2026-12-22 04:44 UTC (first run of the current streak)
- Job / step: `Newest compatible dependencies` → `Check the shipped feature closure`
- Likely cause: this function has too many arguments (8/7) (crates/xberg/src/extractors/pdf/extraction.rs:466)

<details><summary>End of the job log</summary>

```
    Checking wiremock v0.6.5
    Checking tokio-test v0.4.6
    Checking qrcode v0.15.0
    Checking jpeg-encoder v0.7.1
    Checking dotenvy v0.15.7
    Checking xberg-child-test v0.0.0 (/home/runner/work/xberg/xberg/crates/xberg/tests/support/child-process)
error[E0308]: mismatched types
##[error]   --> crates/xberg/src/extractors/pdf/ocr/read_reuse_tests.rs:565:73
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining xberg!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
