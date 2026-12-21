<!-- dark-draft: xberg-io/xberg -->
<!-- draft-state: ready -->
# Upstream issue draft: xberg-io/xberg

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/xberg-io/xberg/issues/new
- **Stars:** 9727 · **Generated:** 2026-12-21T18:37:09.029Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 8 workflows dark on main ("CI Rust", "CI E2E", "CI Integrations", +5 more)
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

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/50821930804 — dark (conclusion: `cancelled`), 2026-12-21 14:26 UTC
- Dark since: 2026-12-04 07:58 UTC (first run of the current streak)
- Job / step: `Build FFI (x86_64-unknown-linux-gnu)`
- Likely cause: Canceling since a higher priority waiting request for ci-e2e-refs/heads/main exists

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

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/50823779910 — dark (conclusion: `failure`), 2026-12-21 14:35 UTC
- Dark since: 2026-12-16 01:17 UTC (first run of the current streak)
- Job / step: `Shipped license graphs` → `Check every shipped graph against deny.toml`
- Likely cause: [rust:check:licenses] ERROR task failed

<details><summary>End of the job log</summary>

```
[rust:check:licenses] $ bash scripts/ci/check-licenses.sh
FAIL xberg-rb (default)
2026-12-21 14:37:00 [ERROR] failed to fetch crates: error: cannot update the lock file /home/runner/work/xberg/xberg/packages/ruby/ext/xberg_rb/native/Cargo.lock because --locked was passed to prevent this
help: to generate the lock file without accessing the network, remove the --locked flag and use --offline instead.
2026-12-21 14:37:00 [ERROR] `cargo metadata` exited with an error: error: cannot update the lock file /home/runner/work/xberg/xberg/packages/ruby/ext/xberg_rb/native/Cargo.lock because --locked was passed to prevent this
help: to generate the lock file without accessing the network, remove the --locked flag and use --offline instead.
[rust:check:licenses] ERROR task failed
##[error]Process completed with exit code 1.
```

</details>

### CI Lint (`.github/workflows/ci-lint.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/50823780611 — dark (conclusion: `failure`), 2026-12-21 14:35 UTC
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
