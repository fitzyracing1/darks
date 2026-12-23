<!-- dark-draft: xberg-io/xberg -->
<!-- draft-state: ready -->
# Upstream issue draft: xberg-io/xberg

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/xberg-io/xberg/issues/new
- **Stars:** 9734 · **Generated:** 2026-12-23T00:49:30.775Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 9 workflows dark on main ("CI Rust", "CI E2E", "CI Integrations", +6 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI Rust (`.github/workflows/ci-rust.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51159898097 — dark (conclusion: `cancelled`), 2026-12-22 20:18 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Job / step: `Rust tests (ubuntu-24.04, integration-1-and-workspace)` → `Run tests (integration,workspace, shard 1/2)`
- Likely cause: Canceling since a higher priority waiting request for ci-rust-refs/heads/main exists

<details><summary>End of the job log</summary>

```
   Compiling jpeg-encoder v0.7.1
     Running `sccache /home/runner/.rustup/toolchains/1.100.1-x86_64-unknown-linux-gnu/bin/rustc --crate-name jpeg_encoder --edition=2024 /home/runner/.cargo/registry/src/index.crates.io-1949cf8c6b5b557f/jpeg-encoder-0.…
   Compiling xberg-child-test v0.0.0 (/home/runner/work/xberg/xberg/crates/xberg/tests/support/child-process)
     Running `sccache /home/runner/.rustup/toolchains/1.100.1-x86_64-unknown-linux-gnu/bin/rustc --crate-name xberg_child_test --edition=2024 crates/xberg/tests/support/child-process/src/lib.rs --error-format=json --jso…
     Running `sccache /home/runner/.rustup/toolchains/1.100.1-x86_64-unknown-linux-gnu/bin/rustc --crate-name xberg_tesseract --edition=2024 crates/xberg-tesseract/src/lib.rs --error-format=json --json=diagnostic-render…
     Running `/home/runner/work/xberg/xberg/target/debug/build/xberg/3579edad3f86bb7e/out/build_script_build`
     Running `sccache /home/runner/.rustup/toolchains/1.100.1-x86_64-unknown-linux-gnu/bin/rustc --crate-name xberg --edition=2024 crates/xberg/src/lib.rs --error-format=json --json=diagnostic-rendered-ansi,artifacts,fu…
##[error]The operation was canceled.
```

</details>

### CI E2E (`.github/workflows/ci-e2e.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51163437035 — dark (conclusion: `failure`), 2026-12-22 20:35 UTC
- Dark since: 2026-12-04 07:58 UTC (first run of the current streak)
- Job / step: `E2E (elixir)` → `Run e2e tests`
- Likely cause: [elixir:e2e] ERROR task failed

<details><summary>End of the job log</summary>

```
[elixir]
[elixir] ..
[elixir] Finished in 3.9 seconds (0.8s async, 3.0s sync)
[elixir] 115 tests, 4 failures
ERROR test failed: elixir — Command failed: cd e2e/elixir && for dir in docx html json pdf text xlsx images; do test -L $dir || ln -sf ../../test_documents/$dir $dir; done && XBERG_BUILD=1 mix test (env: LD_LIBRARY_PATH…
ERROR Command failed: cd e2e/elixir && for dir in docx html json pdf text xlsx images; do test -L $dir || ln -sf ../../test_documents/$dir $dir; done && XBERG_BUILD=1 mix test (env: LD_LIBRARY_PATH, CRAWLBERG_ALLOW_PRIV…
[elixir:e2e] ERROR task failed
##[error]Process completed with exit code 1.
```

</details>

### CI Integrations (`.github/workflows/ci-integrations.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51163437069 — dark (conclusion: `failure`), 2026-12-22 20:35 UTC
- Dark since: 2026-12-09 03:39 UTC (first run of the current streak)
- Job / step: `Node` → `Test integrations against local Node binding`
- Likely cause: [integrations:ci:test:node-all] ERROR task failed

<details><summary>End of the job log</summary>

```
npm warn install-scripts
npm warn install-scripts Run `npm install-scripts ls` to review, or `npm install-scripts approve <pkg>` to allow.
added 224 packages in 4s
> @xberg-io/n8n-nodes-xberg@2.0.0 build
> tsc && gulp build:icons
nodes/Xberg/Xberg.node.ts(102,7): error TS2353: Object literal may only specify known properties, and 'maxCharacters' does not exist in type 'ChunkingConfig'.
[integrations:ci:test:node-all] ERROR task failed
##[error]Process completed with exit code 2.
```

</details>

### CI Focused PR (`.github/workflows/ci-focused-pr.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51163437068 — dark (conclusion: `failure`), 2026-12-22 20:35 UTC
- Dark since: 2026-12-16 01:17 UTC (first run of the current streak)
- Job / step: `Word check of the changed formats` → `Read the documents and compare them with the reference`
- Likely cause: the reference reference was built by tokenizer unrecorded, this checker uses tokenizer 2; its words are not comparable. Run the workflow with 'rebaseline' to replace the reference.

<details><summary>End of the job log</summary>

```
   ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 829.0/829.0 kB 210.2 MB/s eta 0:00:00
Downloading wcwidth-0.9.6-cp310-abi3-manylinux2014_x86_64.manylinux_2_17_x86_64.whl (827 kB)
   ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 827.3/827.3 kB 216.6 MB/s eta 0:00:00
Installing collected packages: wcwidth, regex, msgpack, locate, langcodes, ftfy, wordfreq
Successfully installed ftfy-6.3.1 langcodes-3.5.2 locate-1.1.1 msgpack-1.2.4 regex-2026.12.19 wcwidth-0.9.6 wordfreq-3.1.1
documents on disk: 3903
the reference reference was built by tokenizer unrecorded, this checker uses tokenizer 2; its words are not comparable. Run the workflow with `rebaseline` to replace the reference.
##[error]Process completed with exit code 1.
```

</details>

### CI Lint (`.github/workflows/ci-lint.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51163437206 — dark (conclusion: `failure`), 2026-12-22 20:35 UTC
- Dark since: 2026-12-16 22:35 UTC (first run of the current streak)
- Job / step: `Alef-generated bindings freshness` → `Verify alef-generated bindings are current`
- Likely cause: left behind trailing whitespace

<details><summary>End of the job log</summary>

```
 WARN rustfmt failed, could not format /home/runner/work/xberg/xberg/crates/xberg-py/src/lib.rs: error[internal]: left behind trailing whitespace
     --> <stdin>:52214:52214:1
      |
52214 |
      | ^^^^^^^^
      |
error[internal]: left behind trailing whitespace
##[error]     --> <stdin>:52299:52299:1
```

</details>

### CI Scripts (`.github/workflows/ci-scripts.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51037726100 — dark (conclusion: `failure`), 2026-12-22 10:46 UTC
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
