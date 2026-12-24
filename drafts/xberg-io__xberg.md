<!-- dark-draft: xberg-io/xberg -->
<!-- draft-state: ready -->
# Upstream issue draft: xberg-io/xberg

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/xberg-io/xberg/issues/new
- **Stars:** 9735 · **Generated:** 2026-12-24T06:43:42.451Z
- Nothing in this file has been sent anywhere.

## Skipped: upstream already tracking

- CI Focused PR (`.github/workflows/ci-focused-pr.yaml`): [issue #5006](https://github.com/xberg-io/xberg/issues/5006) "The NLI runtime tests do not build on main: 26 unused items in the ONNX session pool"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: 6 workflows dark on main ("CI Rust", "CI E2E", "CI Integrations", +3 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI Rust (`.github/workflows/ci-rust.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51492510994 — dark (conclusion: `failure`), 2026-12-24 02:33 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Job / step: `Rust tests (ubuntu-24.04, lib-and-integration-0)` → `Run tests (lib,integration, shard 0/2)`
- Likely cause: function 'table_paragraph_from_grpprl' is never used (crates/xberg/src/extraction/doc/papx.rs:159)

<details><summary>End of the job log</summary>

```
   Compiling jpeg-encoder v0.7.1
     Running `sccache /home/runner/.rustup/toolchains/1.100.1-x86_64-unknown-linux-gnu/bin/rustc --crate-name jpeg_encoder --edition=2024 /home/runner/.cargo/registry/src/index.crates.io-1949cf8c6b5b557f/jpeg-encoder-0.…
     Running `/home/runner/work/xberg/xberg/target/debug/build/xberg/3579edad3f86bb7e/out/build_script_build`
     Running `sccache /home/runner/.rustup/toolchains/1.100.1-x86_64-unknown-linux-gnu/bin/rustc --crate-name xberg_tesseract --edition=2024 crates/xberg-tesseract/src/lib.rs --error-format=json --json=diagnostic-render…
     Running `sccache /home/runner/.rustup/toolchains/1.100.1-x86_64-unknown-linux-gnu/bin/rustc --crate-name xberg --edition=2024 crates/xberg/src/lib.rs --error-format=json --json=diagnostic-rendered-ansi,artifacts,fu…
     Running `sccache /home/runner/.rustup/toolchains/1.100.1-x86_64-unknown-linux-gnu/bin/rustc --crate-name xberg --edition=2024 crates/xberg/src/lib.rs --error-format=json --json=diagnostic-rendered-ansi,artifacts,fu…
error: function `list_binding_from_grpprl` is never used
##[error]   --> crates/xberg/src/extraction/doc/papx.rs:153:15
```

</details>

### CI E2E (`.github/workflows/ci-e2e.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51492511172 — dark (conclusion: `failure`), 2026-12-24 02:33 UTC
- Dark since: 2026-12-04 07:58 UTC (first run of the current streak)
- Job / step: `Build FFI (aarch64-unknown-linux-gnu)` → `Build FFI library`
- Likely cause: function 'table_paragraph_from_grpprl' is never used (crates/xberg/src/extraction/doc/papx.rs:159)

<details><summary>End of the job log</summary>

```
     Running `CARGO=/home/runner/.rustup/toolchains/1.100.1-aarch64-unknown-linux-gnu/bin/cargo CARGO_CRATE_NAME=jotdown CARGO_MANIFEST_DIR=/home/runner/.cargo/registry/src/index.crates.io-1949cf8c6b5b557f/jotdown-0.10.…
     Running `CARGO=/home/runner/.rustup/toolchains/1.100.1-aarch64-unknown-linux-gnu/bin/cargo CARGO_CRATE_NAME=xberg CARGO_MANIFEST_DIR=/home/runner/work/xberg/xberg/crates/xberg CARGO_MANIFEST_PATH=/home/runner/work/…
     Running `CARGO=/home/runner/.rustup/toolchains/1.100.1-aarch64-unknown-linux-gnu/bin/cargo CARGO_CFG_FEATURE=analysis,api,api-types,archives,auto-rotate,auto-rotate-types,captioning,chunking,chunking-tokenizers,cla…
[xberg-ffi 2.0.0] cargo:rerun-if-changed=src
[xberg-ffi 2.0.0] cargo:rerun-if-changed=cbindgen.toml
[xberg-ffi 2.0.0] cargo:rerun-if-env-changed=ALEF_EXPORT_GENERATED_HEADERS
error: function `list_binding_from_grpprl` is never used
##[error]   --> crates/xberg/src/extraction/doc/papx.rs:153:15
```

</details>

### CI Integrations (`.github/workflows/ci-integrations.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51492511072 — dark (conclusion: `failure`), 2026-12-24 02:33 UTC
- Dark since: 2026-12-09 03:39 UTC (first run of the current streak)
- Job / step: `Build local integration bindings` → `Build abi3 Python wheel`
- Likely cause: function 'table_paragraph_from_grpprl' is never used (crates/xberg/src/extraction/doc/papx.rs:159)

<details><summary>End of the job log</summary>

```
   Compiling minijinja v3.1.0
   Compiling org v0.3.1
   Compiling xberg-py v2.0.0 (/home/runner/work/xberg/xberg/crates/xberg-py)
   Compiling jotdown v0.10.0
   Compiling similar v3.2.1
   Compiling pyo3-async-runtimes v0.30.0
error: function `list_binding_from_grpprl` is never used
##[error]   --> crates/xberg/src/extraction/doc/papx.rs:153:15
```

</details>

### CI Lint (`.github/workflows/ci-lint.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51517442297 — dark (conclusion: `failure`), 2026-12-24 05:24 UTC
- Dark since: 2026-12-16 22:35 UTC (first run of the current streak)
- Job / step: `Alef-generated bindings freshness` → `Verify alef-generated bindings are current`
- Likely cause: [alef:verify] ERROR task failed

<details><summary>End of the job log</summary>

```
      of which 325 are excluded from the missing-file headings by `[crates.verify].ignore_ephemeral` (declared ephemeral and never committed; still counted in the 350 absent listed above)
    18 declared user-owned by `[workspace.ownership] user_owned` in alef.toml: not written, stamped or content-checked. Remove the pattern to hand a path back to alef (-vv lists them)
  tree walk: 11830 file(s) opened, 1036 never examined (name and extension outside the ownership walk's scan set, or not readable as text)
Missing generated files detected:
  /home/runner/work/xberg/xberg/e2e/zig/mock_server_launcher.zig
  /home/runner/work/xberg/xberg/packages/kotlin-android/src/main/kotlin/io/xberg/XbergBridgeJson.kt
[alef:verify] ERROR task failed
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
