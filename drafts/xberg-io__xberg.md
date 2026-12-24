<!-- dark-draft: xberg-io/xberg -->
<!-- draft-state: ready -->
# Upstream issue draft: xberg-io/xberg

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/xberg-io/xberg/issues/new
- **Stars:** 9738 · **Generated:** 2026-12-24T18:36:16.920Z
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

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51626129258 — dark (conclusion: `cancelled`), 2026-12-24 16:35 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Job / step: `Narrow feature leg (no-ort-target)` → `cargo clippy -p xberg --no-default-features --features no-ort-target --all-targets`
- Likely cause: the trait bound 'std::sync::Arc<xberg::Table>: serde::Serialize' is not satisfied (crates/xberg/tests/blocking_extractor_output_pins.rs:39)

<details><summary>End of the job log</summary>

```
    Checking criterion v0.8.2
    Checking tokio-test v0.4.6
    Checking qrcode v0.15.0
    Checking xberg-child-test v0.0.0 (/home/runner/work/xberg/xberg/crates/xberg/tests/support/child-process)
    Checking dotenvy v0.15.7
    Checking jpeg-encoder v0.7.1
error[E0277]: the trait bound `std::sync::Arc<xberg::Table>: serde::Serialize` is not satisfied
##[error]  --> crates/xberg/tests/blocking_extractor_output_pins.rs:39:29
```

</details>

### CI E2E (`.github/workflows/ci-e2e.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51626129454 — dark (conclusion: `cancelled`), 2026-12-24 16:35 UTC
- Dark since: 2026-12-04 07:58 UTC (first run of the current streak)
- Job / step: `Build FFI (x86_64-unknown-linux-gnu)` → `Build FFI library`
- Likely cause: Canceling since a higher priority waiting request for ci-e2e-refs/heads/main exists

<details><summary>End of the job log</summary>

```
[xberg 2.0.0] cargo::rerun-if-changed=/home/runner/work/xberg/xberg/crates/xberg/src
[xberg 2.0.0] cargo::rerun-if-changed=/home/runner/work/xberg/xberg/crates/xberg/Cargo.toml
[xberg 2.0.0] cargo::rerun-if-changed=/home/runner/work/xberg/xberg/.git/HEAD
[xberg 2.0.0] cargo::rerun-if-changed=/home/runner/work/xberg/xberg/.git/index
[xberg 2.0.0] cargo::rustc-env=XBERG_BUILD_ID=5ee52745a5d36a2a866b5b35613c62ee4e8b26ba
     Running `CARGO=/home/runner/.rustup/toolchains/1.100.1-x86_64-unknown-linux-gnu/bin/cargo CARGO_CRATE_NAME=xberg_tesseract CARGO_MANIFEST_DIR=/home/runner/work/xberg/xberg/crates/xberg-tesseract CARGO_MANIFEST_PATH…
     Running `CARGO=/home/runner/.rustup/toolchains/1.100.1-x86_64-unknown-linux-gnu/bin/cargo CARGO_CRATE_NAME=rmcp CARGO_MANIFEST_DIR=/home/runner/.cargo/registry/src/index.crates.io-1949cf8c6b5b557f/rmcp-3.16.0 CARGO…
##[error]The operation was canceled.
```

</details>

### CI Integrations (`.github/workflows/ci-integrations.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51626129234 — dark (conclusion: `cancelled`), 2026-12-24 16:35 UTC
- Dark since: 2026-12-09 03:39 UTC (first run of the current streak)
- Job / step: `Build local integration bindings` → `Build abi3 Python wheel`
- Likely cause: Canceling since a higher priority waiting request for ci-integrations-refs/heads/main exists

<details><summary>End of the job log</summary>

```
   Compiling strum v0.28.0
   Compiling fontdb v0.24.0
   Compiling unparser-shared v0.12.0
   Compiling pyo3-macros v0.30.1
   Compiling icu_casemap v2.4.0
   Compiling icu_locale_fallback v2.4.0
   Compiling utoipa-gen v6.0.1
##[error]The operation was canceled.
```

</details>

### CI Focused PR (`.github/workflows/ci-focused-pr.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51626129153 — dark (conclusion: `cancelled`), 2026-12-24 16:35 UTC
- Dark since: 2026-12-16 01:17 UTC (first run of the current streak)
- Job / step: `Shipped license graphs` → `Check the third-party notice bundle is current`
- Likely cause: /home/runner/work/xberg/xberg/THIRD_PARTY_LICENSES.md is stale at line 14:

<details><summary>End of the job log</summary>

```
ok   xberg-wasm (default): 0 errors, 46 warnings, 743 licenses accepted
ok   xberg-swift (default): 0 errors, 27 warnings, 863 licenses accepted
ok   xberg-dart (default): 0 errors, 29 warnings, 863 licenses accepted
ok   xberg_nif (default): 0 errors, 34 warnings, 827 licenses accepted
ok   xberg-rb (default): 0 errors, 31 warnings, 841 licenses accepted
checked 12 graphs; 14 license exceptions, each matched by at least one graph
[notices:check] $ python3 scripts/ci/generate-notices.py --check
##[error]/home/runner/work/xberg/xberg/THIRD_PARTY_LICENSES.md is stale at line 14:
```

</details>

### CI Lint (`.github/workflows/ci-lint.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51629180652 — dark (conclusion: `failure`), 2026-12-24 16:54 UTC
- Dark since: 2026-12-16 22:35 UTC (first run of the current streak)
- Job / step: `Alef-generated bindings freshness` → `Verify alef-generated bindings are current`
- Likely cause: [alef:verify] ERROR task failed

<details><summary>End of the job log</summary>

```
      of which 325 are excluded from the missing-file headings by `[crates.verify].ignore_ephemeral` (declared ephemeral and never committed; still counted in the 348 absent listed above)
    18 declared user-owned by `[workspace.ownership] user_owned` in alef.toml: not written, stamped or content-checked. Remove the pattern to hand a path back to alef (-vv lists them)
  tree walk: 11748 file(s) opened, 1040 never examined (name and extension outside the ownership walk's scan set, or not readable as text)
Crates whose generation inputs (Rust sources or alef.toml) changed since their last successful `alef generate`/`alef all` run (rerun to see which files, if any, actually changed):
  xberg
ERROR generated bindings, versions, or snippet coverage are out of date
[alef:verify] ERROR task failed
##[error]Process completed with exit code 1.
```

</details>

### CI Scripts (`.github/workflows/ci-scripts.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51622566284 — dark (conclusion: `failure`), 2026-12-24 16:14 UTC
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
