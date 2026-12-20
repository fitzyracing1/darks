<!-- dark-draft: xberg-io/xberg -->
<!-- draft-state: ready -->
# Upstream issue draft: xberg-io/xberg

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/xberg-io/xberg/issues/new
- **Stars:** 9723 · **Generated:** 2026-12-20T12:37:03.294Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Skipped: upstream already tracking

- CI E2E (`.github/workflows/ci-e2e.yaml`): [issue #4315](https://github.com/xberg-io/xberg/issues/4315) "ci(e2e): nine E2E legs fail on main"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: 6 workflows dark on main ("CI Rust", "CI Integrations", "CI Focused PR", +3 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI Rust (`.github/workflows/ci-rust.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/50621427238 — dark (conclusion: `cancelled`), 2026-12-20 11:51 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Job / step: `Rust (windows-latest, static-embeddings link)` → `Install system dependencies`
- Likely cause: Canceling since a higher priority waiting request for ci-rust-refs/heads/main exists

<details><summary>End of the job log</summary>

```
  Compiling...
  osdetect.cpp
  output.cpp
  pageiterator.cpp
  pagesegmain.cpp
  pagewalk.cpp
Attempting to cancel the build...
##[error]The operation was canceled.
```

</details>

### CI Integrations (`.github/workflows/ci-integrations.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/50622900766 — dark (conclusion: `failure`), 2026-12-20 12:06 UTC
- Dark since: 2026-12-09 03:39 UTC (first run of the current streak)
- Job / step: `Build local integration bindings` → `Build abi3 Python wheel`
- Likely cause: file not found for module 'rectify' (crates/xberg/src/layout/mod.rs:52)

<details><summary>End of the job log</summary>

```
   Compiling xberg-py v2.0.0 (/home/runner/work/xberg/xberg/crates/xberg-py)
   Compiling minijinja v3.1.0
   Compiling jotdown v0.10.0
   Compiling org v0.3.1
   Compiling pyo3-async-runtimes v0.30.0
warning: ignoring -C extra-filename flag due to -o flag
error[E0583]: file not found for module `pp_doclayout_v4`
##[error] --> crates/xberg/src/layout/models/mod.rs:9:1
```

</details>

### CI Focused PR (`.github/workflows/ci-focused-pr.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/50622900726 — dark (conclusion: `failure`), 2026-12-20 12:06 UTC
- Dark since: 2026-12-16 01:17 UTC (first run of the current streak)
- Job / step: `Word check of the changed formats` → `Build the release CLI`
- Likely cause: file not found for module 'rectify' (crates/xberg/src/layout/mod.rs:52)

<details><summary>End of the job log</summary>

```
   Compiling xberg-cli v2.0.0 (/home/runner/work/xberg/xberg/crates/xberg-cli)
   Compiling similar v3.2.1
   Compiling minijinja v3.1.0
   Compiling org v0.3.1
   Compiling clap_complete v4.6.12
warning: ignoring -C extra-filename flag due to -o flag
error[E0583]: file not found for module `pp_doclayout_v4`
##[error] --> crates/xberg/src/layout/models/mod.rs:9:1
```

</details>

### CI Lint (`.github/workflows/ci-lint.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/50622901099 — dark (conclusion: `failure`), 2026-12-20 12:06 UTC
- Dark since: 2026-12-16 22:35 UTC (first run of the current streak)
- Job / step: `Docs snippets gate` → `Run docs snippets gate`
- Likely cause: [docs:snippets:all] ERROR task failed

<details><summary>End of the job log</summary>

```
 WARN snippet audit: docs-site/src/content/docs/reference/api-rust.md:37240 (UnrecognizedFenceLanguage) fenced code language `compile_fail,E0004` names no binding target and is not a recognized display tag; it will not …
 WARN snippet audit: docs-site/src/content/docs/reference/api-swift.md:9821 (UnrecognizedFenceLanguage) fenced code language `compile_fail,E0004` names no binding target and is not a recognized display tag; it will not …
 WARN snippet audit: docs-site/src/content/docs/reference/api-typescript.md:10081 (UnrecognizedFenceLanguage) fenced code language `compile_fail,E0004` names no binding target and is not a recognized display tag; it wil…
 WARN snippet audit: docs-site/src/content/docs/reference/api-wasm.md:9432 (UnrecognizedFenceLanguage) fenced code language `compile_fail,E0004` names no binding target and is not a recognized display tag; it will not b…
 WARN snippet audit: docs-site/src/content/docs/reference/api-zig.md:9940 (UnrecognizedFenceLanguage) fenced code language `compile_fail,E0004` names no binding target and is not a recognized display tag; it will not be…
 WARN snippet audit: docs-site/src/content/docs/reference/errors.md:56 (UnrecognizedFenceLanguage) fenced code language `compile_fail,E0004` names no binding target and is not a recognized display tag; it will not be va…
[docs:snippets:all] ERROR task failed
##[error]Process completed with exit code 1.
```

</details>

### CI Scripts (`.github/workflows/ci-scripts.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/50611685448 — dark (conclusion: `failure`), 2026-12-20 10:10 UTC
- Dark since: 2026-12-18 21:31 UTC (first run of the current streak)
- Job / step: `Bats on macos-26` → `Run the shell contract tests`
- Likely cause: ok 854 WASM test runner should propagate the actual wasm-pack test failure

<details><summary>End of the job log</summary>

```
ok 853 WASM test runner should reject a failing executed POSIX probe rather than only checking the binary exists
ok 854 WASM test runner should propagate the actual wasm-pack test failure
The following warnings were encountered during tests:
BW02: Using flags on `run` requires at least BATS_VERSION=1.5.0. Use `bats_require_minimum_version 1.5.0` to fix this message.
      (from function `bats_warn_minimum_guaranteed_version' in file /Users/runner/work/_temp/bats/bats-core-1.14.0/lib/bats-core/warnings.bash, line 32,
       from function `run' in file /Users/runner/work/_temp/bats/bats-core-1.14.0/lib/bats-core/test_functions.bash, line 359,
       in test file scripts/tests/bats/benchmark_liteparse.bats, line 26)
##[error]Process completed with exit code 1.
```

</details>

### CI Mobile (`.github/workflows/ci-mobile.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/50621427214 — dark (conclusion: `cancelled`), 2026-12-20 11:51 UTC
- Dark since: 2026-12-20 05:32 UTC (first run of the current streak)
- Job / step: `iOS cargo check (aarch64-apple-ios)` → `cargo check xberg-swift`
- Likely cause: Canceling since a higher priority waiting request for ci-mobile-refs/heads/main exists

<details><summary>End of the job log</summary>

```
    Checking rustls-platform-verifier v0.7.1
    Checking rand_distr v0.5.1
    Checking rustls-native-certs v0.8.5
    Checking half v2.7.1
    Checking hyper-rustls v0.27.10
   Compiling thiserror-impl v1.0.69
    Checking tower-http v0.6.11
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining xberg!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
