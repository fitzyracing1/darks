<!-- dark-draft: xberg-io/xberg -->
<!-- draft-state: ready -->
# Upstream issue draft: xberg-io/xberg

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/xberg-io/xberg/issues/new
- **Stars:** 9732 · **Generated:** 2026-12-22T18:36:40.640Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 10 workflows dark on main ("CI Rust", "CI E2E", "CI Integrations", +7 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI Rust (`.github/workflows/ci-rust.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51130357778 — dark (conclusion: `cancelled`), 2026-12-22 18:01 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Job / step: `Rust tests (ubuntu-24.04-arm, lib-and-integration-0)` → `Run tests (lib,integration, shard 0/2)`
- Likely cause: Canceling since a higher priority waiting request for ci-rust-refs/heads/main exists

<details><summary>End of the job log</summary>

```
   Compiling xet-client v1.8.2
     Running `sccache /home/runner/.rustup/toolchains/1.100.1-aarch64-unknown-linux-gnu/bin/rustc --crate-name xet_client --edition=2024 /home/runner/.cargo/registry/src/index.crates.io-1949cf8c6b5b557f/xet-client-1.8.2…
     Running `/home/runner/work/xberg/xberg/target/debug/build/typst-utils/d59ef20776519b2a/out/build_script_build`
     Running `/home/runner/work/xberg/xberg/target/debug/build/icu_segmenter_data/e5aa64a6d7bde8c5/out/build_script_build`
     Running `/home/runner/work/xberg/xberg/target/debug/build/rust_decimal/83d97b1ffa8816a2/out/build_script_build`
   Compiling tree-sitter-language-pack v2.2.0
     Running `sccache /home/runner/.rustup/toolchains/1.100.1-aarch64-unknown-linux-gnu/bin/rustc --crate-name build_script_build --edition=2024 /home/runner/.cargo/registry/src/index.crates.io-1949cf8c6b5b557f/tree-sit…
##[error]The operation was canceled.
```

</details>

### CI E2E (`.github/workflows/ci-e2e.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51130357645 — dark (conclusion: `cancelled`), 2026-12-22 18:01 UTC
- Dark since: 2026-12-04 07:58 UTC (first run of the current streak)
- Job / step: `Build FFI (x86_64-unknown-linux-gnu)` → `Build FFI library`
- Likely cause: Canceling since a higher priority waiting request for ci-e2e-refs/heads/main exists

<details><summary>End of the job log</summary>

```
[xberg-tesseract 2.0.0] [  1%] Building CXX object CMakeFiles/libtesseract.dir/src/arch/intsimdmatrix.cpp.o
[xberg-tesseract 2.0.0] /usr/bin/g++ -DCMAKE_BUILD -DHAVE_AVX -DHAVE_AVX2 -DHAVE_AVX512F -DHAVE_CONFIG_H -DHAVE_FMA -DHAVE_SSE4_1 -DOPENMP_SIMD -D_SILENCE_STDEXT_HASH_DEPRECATION_WARNINGS=1 -I/home/runner/work/xberg/xbe…
[xberg-tesseract 2.0.0] [  2%] Building CXX object CMakeFiles/libtesseract.dir/src/arch/dotproductavx.cpp.o
[xberg-tesseract 2.0.0] /usr/bin/g++ -DCMAKE_BUILD -DHAVE_AVX -DHAVE_AVX2 -DHAVE_AVX512F -DHAVE_CONFIG_H -DHAVE_FMA -DHAVE_SSE4_1 -DOPENMP_SIMD -D_SILENCE_STDEXT_HASH_DEPRECATION_WARNINGS=1 -I/home/runner/work/xberg/xbe…
[xberg-tesseract 2.0.0] [  2%] Building CXX object CMakeFiles/libtesseract.dir/src/arch/functionsavx2.cpp.o
[xberg-tesseract 2.0.0] /usr/bin/g++ -DCMAKE_BUILD -DHAVE_AVX -DHAVE_AVX2 -DHAVE_AVX512F -DHAVE_CONFIG_H -DHAVE_FMA -DHAVE_SSE4_1 -DOPENMP_SIMD -D_SILENCE_STDEXT_HASH_DEPRECATION_WARNINGS=1 -I/home/runner/work/xberg/xbe…
   Compiling hf-hub v1.0.0
##[error]The operation was canceled.
```

</details>

### CI Integrations (`.github/workflows/ci-integrations.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51130357601 — dark (conclusion: `cancelled`), 2026-12-22 18:01 UTC
- Dark since: 2026-12-09 03:39 UTC (first run of the current streak)
- Job / step: `Build local integration bindings` → `Build abi3 Python wheel`
- Likely cause: Canceling since a higher priority waiting request for ci-integrations-refs/heads/main exists

<details><summary>End of the job log</summary>

```
   Compiling strength_reduce v0.2.4
   Compiling icu_segmenter_data v2.4.0
   Compiling alloc-no-stdlib v2.0.4
   Compiling entities v1.0.1
   Compiling toml_write v0.1.2
   Compiling typst-utils v0.15.1
   Compiling notify v9.0.0
##[error]The operation was canceled.
```

</details>

### CI Focused PR (`.github/workflows/ci-focused-pr.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51130357519 — dark (conclusion: `cancelled`), 2026-12-22 18:01 UTC
- Dark since: 2026-12-16 01:17 UTC (first run of the current streak)
- Job / step: `Shipped license graphs` → `Check the third-party notice bundle is current`
- Likely cause: /home/runner/work/xberg/xberg/THIRD_PARTY_LICENSES.md is stale at line 14:

<details><summary>End of the job log</summary>

```
ok   xberg-wasm (default): 0 errors, 45 warnings, 741 licenses accepted
ok   xberg-swift (default): 0 errors, 26 warnings, 861 licenses accepted
ok   xberg-dart (default): 0 errors, 28 warnings, 861 licenses accepted
ok   xberg_nif (default): 0 errors, 33 warnings, 823 licenses accepted
ok   xberg-rb (default): 0 errors, 30 warnings, 837 licenses accepted
checked 12 graphs; 14 license exceptions, each matched by at least one graph
[notices:check] $ python3 scripts/ci/generate-notices.py --check
##[error]/home/runner/work/xberg/xberg/THIRD_PARTY_LICENSES.md is stale at line 14:
```

</details>

### CI Lint (`.github/workflows/ci-lint.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51130358201 — dark (conclusion: `cancelled`), 2026-12-22 18:01 UTC
- Dark since: 2026-12-16 22:35 UTC (first run of the current streak)
- Job / step: `Plugin bundle freshness` → `Verify generated plugin bundles are current`
- Likely cause: run cancelled in job "Plugin bundle freshness"

<details><summary>End of the job log</summary>

```
  changed      plugin/.pi/prompts/xberg-ocr.md (xberg)
  changed      plugin/.claude-plugin/marketplace.json (xberg)
  changed      plugin/.cursor-plugin/marketplace.json (xberg)
  changed      plugin/.github/plugin/marketplace.json (xberg)
  changed      plugin/.ai-rulez-generated.json (xberg)
Error: generated plugin output is stale
Hint: Run ai-rulez generate --plugin and commit the regenerated output
##[error]Process completed with exit code 2.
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

### CI Docker (`.github/workflows/ci-docker.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51056071517 — dark (conclusion: `failure`), 2026-12-22 12:21 UTC
- Dark since: 2026-12-22 12:21 UTC (first run of the current streak)
- Job / step: `Docker (full)` → `Build Docker image`
- Likely cause: buildx failed with: failed to build: failed to solve: error writing layer blob: not_found

<details><summary>End of the job log</summary>

```
#64 ERROR: error writing layer blob: not_found
------
 > exporting to GitHub Actions Cache:
------
ERROR: failed to build: failed to solve: error writing layer blob: not_found
builder-e04d3f90-670c-4243-9ed8-1d22a143ba6e/builder-e04d3f90-670c-4243-9ed8-1d22a143ba6e0/2ia7i72ozbo1jaibp48vbcrts
Build summary supported!
##[error]buildx failed with: failed to build: failed to solve: error writing layer blob: not_found
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining xberg!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
