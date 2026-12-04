<!-- dark-draft: xberg-io/xberg -->
<!-- draft-state: ready -->
# Upstream issue draft: xberg-io/xberg

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/xberg-io/xberg/issues/new
- **Stars:** 9657 · **Generated:** 2026-12-04T12:44:49.524Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 7 workflows dark on main ("CI Rust", "CI Lint", "CI Integrations", +4 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI Rust (`.github/workflows/ci-rust.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/47294482425 — dark (conclusion: `failure`), 2026-12-04 08:05 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Job / step: `Rust (ubuntu-24.04-arm)` → `Run clippy`
- Likely cause: mismatched types (crates/xberg/src/pdf/object_graph.rs:99)

<details><summary>End of the job log</summary>

```
    Checking serde-wasm-bindgen v0.6.5
   Compiling swift-bridge-macro v0.1.59
   Compiling wasm-bindgen-test-macro v0.3.80
    Checking wasm-bindgen-test-shared v0.2.130
    Checking swift-bridge v0.1.59
    Checking wasm-bindgen-test v0.3.80
error[E0308]: mismatched types
##[error]   --> crates/xberg/src/extractors/pdf/ocr/number_recovery/shape_proof.rs:704:104
```

</details>

### CI Lint (`.github/workflows/ci-lint.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/47294483039 — dark (conclusion: `failure`), 2026-12-04 08:05 UTC
- Dark since: 2026-12-02 06:45 UTC (first run of the current streak)
- Job / step: `Benchmark script regressions` → `Enforce main-only CI`
- Likely cause: [ci:verify:main-only] ERROR task failed

<details><summary>End of the job log</summary>

```
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
AssertionError: CI workflow inventory changed
----------------------------------------------------------------------
Ran 23 tests in 0.418s
FAILED (failures=4)
Checked 85 jobs across 19 CI workflows
[ci:verify:main-only] ERROR task failed
##[error]Process completed with exit code 1.
```

</details>

### CI Integrations (`.github/workflows/ci-integrations.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/47294482308 — dark (conclusion: `failure`), 2026-12-04 08:05 UTC
- Dark since: 2026-12-04 07:58 UTC (first run of the current streak)
- Job / step: `Build local integration bindings` → `Build abi3 Python wheel`
- Likely cause: mismatched types (crates/xberg/src/pdf/object_graph.rs:99)

<details><summary>End of the job log</summary>

```
   Compiling org v0.3.1
   Compiling xberg-py v1.6.0 (/home/runner/work/xberg/xberg/crates/xberg-py)
   Compiling similar v3.2.1
   Compiling minijinja v3.1.0
   Compiling jotdown v0.10.0
   Compiling pyo3-async-runtimes v0.30.0
error[E0308]: mismatched types
##[error]   --> crates/xberg/src/extractors/pdf/ocr/number_recovery/shape_proof.rs:704:104
```

</details>

### CI E2E (`.github/workflows/ci-e2e.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/47294482415 — dark (conclusion: `failure`), 2026-12-04 08:05 UTC
- Dark since: 2026-12-04 07:58 UTC (first run of the current streak)
- Job / step: `Build FFI (aarch64-unknown-linux-gnu)` → `Build FFI library`
- Likely cause: mismatched types (crates/xberg/src/pdf/object_graph.rs:99)

<details><summary>End of the job log</summary>

```
     Running `CARGO=/home/runner/.rustup/toolchains/1.100.0-aarch64-unknown-linux-gnu/bin/cargo CARGO_CRATE_NAME=org CARGO_MANIFEST_DIR=/home/runner/.cargo/registry/src/index.crates.io-1949cf8c6b5b557f/org-0.3.1 CARGO_M…
     Running `CARGO=/home/runner/.rustup/toolchains/1.100.0-aarch64-unknown-linux-gnu/bin/cargo CARGO_CRATE_NAME=xberg CARGO_MANIFEST_DIR=/home/runner/work/xberg/xberg/crates/xberg CARGO_MANIFEST_PATH=/home/runner/work/…
     Running `CARGO=/home/runner/.rustup/toolchains/1.100.0-aarch64-unknown-linux-gnu/bin/cargo CARGO_CFG_FEATURE=analysis,api,api-types,archives,auto-rotate,auto-rotate-types,captioning,chunking,chunking-tokenizers,cla…
[xberg-ffi 1.6.0] cargo:rerun-if-changed=src
[xberg-ffi 1.6.0] cargo:rerun-if-changed=cbindgen.toml
[xberg-ffi 1.6.0] cargo:rerun-if-env-changed=ALEF_EXPORT_GENERATED_HEADERS
error[E0308]: mismatched types
##[error]   --> crates/xberg/src/extractors/pdf/ocr/number_recovery/shape_proof.rs:704:104
```

</details>

### CI Mobile (`.github/workflows/ci-mobile.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/47294482390 — dark (conclusion: `failure`), 2026-12-04 08:05 UTC
- Dark since: 2026-12-04 07:58 UTC (first run of the current streak)
- Job / step: `iOS cargo check (aarch64-apple-ios-sim)` → `cargo check xberg-dart`
- Likely cause: mismatched types (crates/xberg/src/pdf/object_graph.rs:99)

<details><summary>End of the job log</summary>

```
   Compiling delegate-attr v0.3.1
    Checking fs2 v0.4.3
    Checking jotdown v0.10.0
    Checking similar v3.2.1
   Compiling xberg-dart v1.6.0 (/Users/runner/work/xberg/xberg/packages/dart/rust)
    Checking org v0.3.1
error[E0308]: mismatched types
##[error]   --> crates/xberg/src/extractors/pdf/ocr/number_recovery/shape_proof.rs:704:104
```

</details>

### CI Docker (`.github/workflows/ci-docker.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/47294482321 — dark (conclusion: `failure`), 2026-12-04 08:05 UTC
- Dark since: 2026-12-04 07:58 UTC (first run of the current streak)
- Job / step: `Docker (cli)` → `Build Docker image`
- Likely cause: buildx failed with: failed to build: failed to solve: process "/bin/ash -o pipefail -c : \"${XBERG_BUILD_ID:?must be passed: --build-arg XBERG_BUILD_ID=<commit sha>; see crates/xberg/build.rs}\" &&     cargo build --profile release-musl --p

<details><summary>End of the job log</summary>

```
  95 | >>>     cp target/release-musl/xberg /build/xberg && \
  96 | >>>     strip /build/xberg
  97 |
--------------------
ERROR: failed to build: failed to solve: process "/bin/ash -o pipefail -c : \"${XBERG_BUILD_ID:?must be passed: --build-arg XBERG_BUILD_ID=<commit sha>; see crates/xberg/build.rs}\" &&     cargo build --profile release-…
builder-cf4d2904-20c2-4f51-87cd-60ad69c97fdd/builder-cf4d2904-20c2-4f51-87cd-60ad69c97fdd0/i0uzvl9y065o6bcoeuydnh9fj
Build summary supported!
##[error]buildx failed with: failed to build: failed to solve: process "/bin/ash -o pipefail -c : \"${XBERG_BUILD_ID:?must be passed: --build-arg XBERG_BUILD_ID=<commit sha>; see crates/xberg/build.rs}\" &&     cargo bu…
```

</details>

### CI Focused PR (`.github/workflows/ci-focused-pr.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/47294482403 — dark (conclusion: `failure`), 2026-12-04 08:05 UTC
- Dark since: 2026-12-04 07:58 UTC (first run of the current streak)
- Job / step: `Shipped license graphs` → `Check every shipped graph against deny.toml`
- Likely cause: [rust:check:licenses] ERROR task failed

<details><summary>End of the job log</summary>

```
versions that meet the requirements `^2.8.0` (locked to 2.8.0) are: 2.8.0
all possible versions conflict with previously selected packages
  previously selected package `liter-llm v2.8.1`
    ... which satisfies dependency `liter-llm = "^2.8.1"` of package `xberg v1.6.0 (/home/runner/work/xberg/xberg/crates/xberg)`
    ... which satisfies path dependency `xberg` (locked to 1.6.0) of package `xberg_nif v1.6.0 (/home/runner/work/xberg/xberg/packages/elixir/native/xberg_nif)`
failed to select a version for `liter-llm` which could resolve this conflict
[rust:check:licenses] ERROR task failed
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining xberg!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
