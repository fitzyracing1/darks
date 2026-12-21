<!-- dark-draft: xberg-io/xberg -->
<!-- draft-state: ready -->
# Upstream issue draft: xberg-io/xberg

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/xberg-io/xberg/issues/new
- **Stars:** 9725 · **Generated:** 2026-12-21T06:50:21.259Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 11 workflows dark on main ("CI Rust", "CI E2E", "CI Integrations", +8 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI Rust (`.github/workflows/ci-rust.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/50730225320 — dark (conclusion: `failure`), 2026-12-21 04:44 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Job / step: `Crate package verification` → `Package and verify published crates`
- Likely cause: cannot borrow data in an 'Arc' as mutable

<details><summary>End of the job log</summary>

```
   Compiling lru v0.19.2
   Compiling minijinja v3.1.0
   Compiling xberg-cli v2.0.0 (/home/runner/work/xberg/xberg/target/package/xberg-cli-2.0.0)
   Compiling similar v3.2.1
   Compiling org v0.3.1
   Compiling clap_complete v4.6.12
error[E0308]: mismatched types
##[error]    --> /home/runner/.cargo/registry/src/-dc5fc197b12f9bfa/xberg-2.0.0/src/paddle_ocr/backend.rs:2395:13
```

</details>

### CI E2E (`.github/workflows/ci-e2e.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/50730225169 — dark (conclusion: `failure`), 2026-12-21 04:44 UTC
- Dark since: 2026-12-04 07:58 UTC (first run of the current streak)
- Job / step: `Build FFI (aarch64-unknown-linux-gnu)` → `Build FFI library`
- Likely cause: cannot borrow data in an 'Arc' as mutable (crates/xberg/src/extractors/pdf/ocr/orientation_retry.rs:772)

<details><summary>End of the job log</summary>

```
     Running `CARGO=/home/runner/.rustup/toolchains/1.100.1-aarch64-unknown-linux-gnu/bin/cargo CARGO_CRATE_NAME=similar CARGO_MANIFEST_DIR=/home/runner/.cargo/registry/src/index.crates.io-1949cf8c6b5b557f/similar-3.2.1…
     Running `CARGO=/home/runner/.rustup/toolchains/1.100.1-aarch64-unknown-linux-gnu/bin/cargo CARGO_CRATE_NAME=xberg CARGO_MANIFEST_DIR=/home/runner/work/xberg/xberg/crates/xberg CARGO_MANIFEST_PATH=/home/runner/work/…
     Running `CARGO=/home/runner/.rustup/toolchains/1.100.1-aarch64-unknown-linux-gnu/bin/cargo CARGO_CFG_FEATURE=analysis,api,api-types,archives,auto-rotate,auto-rotate-types,captioning,chunking,chunking-tokenizers,cla…
[xberg-ffi 2.0.0] cargo:rerun-if-changed=src
[xberg-ffi 2.0.0] cargo:rerun-if-changed=cbindgen.toml
[xberg-ffi 2.0.0] cargo:rerun-if-env-changed=ALEF_EXPORT_GENERATED_HEADERS
error[E0308]: mismatched types
##[error]    --> crates/xberg/src/paddle_ocr/backend.rs:2395:13
```

</details>

### CI Integrations (`.github/workflows/ci-integrations.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/50730225051 — dark (conclusion: `failure`), 2026-12-21 04:44 UTC
- Dark since: 2026-12-09 03:39 UTC (first run of the current streak)
- Job / step: `Build local integration bindings` → `Build abi3 Python wheel`
- Likely cause: cannot borrow data in an 'Arc' as mutable (crates/xberg/src/extractors/pdf/ocr/orientation_retry.rs:772)

<details><summary>End of the job log</summary>

```
   Compiling jotdown v0.10.0
   Compiling minijinja v3.1.0
   Compiling similar v3.2.1
   Compiling org v0.3.1
   Compiling xberg-py v2.0.0 (/home/runner/work/xberg/xberg/crates/xberg-py)
   Compiling pyo3-async-runtimes v0.30.0
error[E0308]: mismatched types
##[error]    --> crates/xberg/src/paddle_ocr/backend.rs:2395:13
```

</details>

### CI Focused PR (`.github/workflows/ci-focused-pr.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/50730225126 — dark (conclusion: `failure`), 2026-12-21 04:44 UTC
- Dark since: 2026-12-16 01:17 UTC (first run of the current streak)
- Job / step: `Focused pdf-regression-pages` → `Run exact regression tests`
- Likely cause: [rust:test:focused-pr] ERROR task failed

<details><summary>End of the job log</summary>

```
note: Some details are omitted, run with `RUST_BACKTRACE=full` for a verbose backtrace.
failures:
    regression_pages_match_their_markdown_snapshots
test result: FAILED. 27 passed; 1 failed; 0 ignored; 0 measured; 0 filtered out; finished in 5.42s
error: test failed, to rerun pass `-p xberg --test pdf_regression_pages`
Finished in 130.02s
[rust:test:focused-pr] ERROR task failed
##[error]Process completed with exit code 101.
```

</details>

### CI Lint (`.github/workflows/ci-lint.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/50730225446 — dark (conclusion: `failure`), 2026-12-21 04:44 UTC
- Dark since: 2026-12-16 22:35 UTC (first run of the current streak)
- Job / step: `Benchmark script regressions` → `Enforce main-only CI`
- Likely cause: [ci:verify:main-only] ERROR task failed

<details><summary>End of the job log</summary>

```
    assert self.wiring_problems(load_workflow()) == []
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
AssertionError
----------------------------------------------------------------------
Ran 68 tests in 88.037s
FAILED (failures=7)
[ci:verify:main-only] ERROR task failed
##[error]Process completed with exit code 1.
```

</details>

### CI Scripts (`.github/workflows/ci-scripts.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/50730225154 — dark (conclusion: `failure`), 2026-12-21 04:44 UTC
- Dark since: 2026-12-18 21:31 UTC (first run of the current streak)
- Job / step: `Bats on macos-26` → `Run the shell contract tests`
- Likely cause: ok 855 WASM test runner should propagate the actual wasm-pack test failure

<details><summary>End of the job log</summary>

```
ok 854 WASM test runner should reject a failing executed POSIX probe rather than only checking the binary exists
ok 855 WASM test runner should propagate the actual wasm-pack test failure
The following warnings were encountered during tests:
BW02: Using flags on `run` requires at least BATS_VERSION=1.5.0. Use `bats_require_minimum_version 1.5.0` to fix this message.
      (from function `bats_warn_minimum_guaranteed_version' in file /Users/runner/work/_temp/bats/bats-core-1.14.0/lib/bats-core/warnings.bash, line 32,
       from function `run' in file /Users/runner/work/_temp/bats/bats-core-1.14.0/lib/bats-core/test_functions.bash, line 359,
       in test file scripts/tests/bats/benchmark_liteparse.bats, line 26)
##[error]Process completed with exit code 1.
```

</details>

### AI-Rulez validation (`.github/workflows/ai-rulez-validation.yml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/50654538070 — dark (conclusion: `failure`), 2026-12-20 17:07 UTC
- Dark since: 2026-12-20 17:07 UTC (first run of the current streak)
- Job / step: `validate / Validate AI-Rulez` → `Validate AI-Rulez`
- Likely cause: risk (advisory, never fails the run): high (score 26/100)

<details><summary>End of the job log</summary>

```
validation: 1 error(s), 0 warning(s), 1 info across 1 root(s)
  AR752 sbom-lock-out-of-sync        1
  AR964 load-budget-exceeded         1
risk (advisory, never fails the run): high (score 26/100)
  high       25  .ai-rulez/ai-rulez.lock
  low         1  .ai-rulez/config.toml
AI-Rulez validation failed: Command ('ai-rulez', '-C', '/home/runner/work/xberg/xberg/.ai-rulez', 'validate', '--strict', '--no-local') returned non-zero exit status 2.
##[error]Process completed with exit code 1.
```

</details>

### CI Corpus Baseline (`.github/workflows/ci-corpus-baseline.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/50721216108 — dark (conclusion: `failure`), 2026-12-21 03:26 UTC
- Dark since: 2026-12-21 03:26 UTC (first run of the current streak)
- Job / step: `Check shard 0/2` → `Read the documents of shard 0/2 and compare them with the reference`
- Likely cause: {"expected_inputs": 1, "actual_ocr_inputs": 1, "expected_tokens": 60, "actual_tokens": 60}

<details><summary>End of the job log</summary>

```
	libpthread.so.0 => /usr/lib/x86_64-linux-gnu/libpthread.so.0 (0x00007fadb59c9000)
/home/runner/work/_temp/tessdata/eng.traineddata: OK
/home/runner/work/_temp/tessdata/osd.traineddata: OK
Reference: run 50575386348, commit ce2d287a808675f76ea884c7376da62c2fc81684
documents on disk: 3903
documents in the reference: 3777
the reference reference was built by tokenizer unrecorded, this checker uses tokenizer 2; its words are not comparable. Run the workflow with `rebaseline` to replace the reference.
##[error]Process completed with exit code 1.
```

</details>

### CI Mobile (`.github/workflows/ci-mobile.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/50730225052 — dark (conclusion: `failure`), 2026-12-21 04:44 UTC
- Dark since: 2026-12-21 04:44 UTC (first run of the current streak)
- Job / step: `iOS cargo check (aarch64-apple-ios)` → `cargo check xberg-dart`
- Likely cause: cannot borrow data in an 'Arc' as mutable (crates/xberg/src/extractors/pdf/ocr/orientation_retry.rs:772)

<details><summary>End of the job log</summary>

```
   Compiling delegate-attr v0.3.1
    Checking fs2 v0.4.3
   Compiling xberg-dart v2.0.0 (/Users/runner/work/xberg/xberg/packages/dart/rust)
    Checking org v0.3.1
    Checking similar v3.2.1
    Checking jotdown v0.10.0
error[E0308]: mismatched types
##[error]    --> crates/xberg/src/paddle_ocr/backend.rs:2395:13
```

</details>

### CI Docker (`.github/workflows/ci-docker.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/50730225143 — dark (conclusion: `failure`), 2026-12-21 04:44 UTC
- Dark since: 2026-12-21 04:44 UTC (first run of the current streak)
- Job / step: `Docker (cli)` → `Build Docker image`
- Likely cause: buildx failed with: failed to build: failed to solve: process "/bin/ash -o pipefail -c : \"${XBERG_BUILD_ID:?must be passed: --build-arg XBERG_BUILD_ID=<commit sha>; see crates/xberg/build.rs}\" &&     cargo build --profile release-musl --p

<details><summary>End of the job log</summary>

```
  96 | >>>     cp target/release-musl/xberg /build/xberg && \
  97 | >>>     strip /build/xberg
  98 |
--------------------
ERROR: failed to build: failed to solve: process "/bin/ash -o pipefail -c : \"${XBERG_BUILD_ID:?must be passed: --build-arg XBERG_BUILD_ID=<commit sha>; see crates/xberg/build.rs}\" &&     cargo build --profile release-…
builder-93554716-83d4-4018-bd2a-8fbb249bcb01/builder-93554716-83d4-4018-bd2a-8fbb249bcb010/0c7gm28hmvakn6tk70dcpabbv
Build summary supported!
##[error]buildx failed with: failed to build: failed to solve: process "/bin/ash -o pipefail -c : \"${XBERG_BUILD_ID:?must be passed: --build-arg XBERG_BUILD_ID=<commit sha>; see crates/xberg/build.rs}\" &&     cargo bu…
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

If this is already known or expected, feel free to close. Thanks for maintaining xberg!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
