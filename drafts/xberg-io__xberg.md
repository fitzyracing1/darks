<!-- dark-draft: xberg-io/xberg -->
<!-- draft-state: ready -->
# Upstream issue draft: xberg-io/xberg

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/xberg-io/xberg/issues/new
- **Stars:** 9684 · **Generated:** 2026-12-10T12:49:41.247Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 7 workflows dark on main ("CI Rust", "CI E2E", "CI Focused PR", +4 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI Rust (`.github/workflows/ci-rust.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/48543474595 — dark (conclusion: `cancelled`), 2026-12-10 12:14 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Job / step: `Rust tract-only (no-ORT)` → `Run no-ORT tract tests`
- Likely cause: Canceling since a higher priority waiting request for ci-rust-refs/heads/main exists

<details><summary>End of the job log</summary>

```
   Compiling rustls-platform-verifier v0.7.1
   Compiling tokio-rustls v0.26.6
   Compiling digest v0.10.7
   Compiling hyper-rustls v0.27.10
   Compiling cipher v0.5.2
   Compiling num-rational v0.4.2
   Compiling reqwest v0.13.5
##[error]The operation was canceled.
```

</details>

### CI E2E (`.github/workflows/ci-e2e.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/48543474678 — dark (conclusion: `cancelled`), 2026-12-10 12:14 UTC
- Dark since: 2026-12-04 07:58 UTC (first run of the current streak)
- Job / step: `Build FFI (aarch64-unknown-linux-gnu)` → `Build FFI library`
- Likely cause: Canceling since a higher priority waiting request for ci-e2e-refs/heads/main exists

<details><summary>End of the job log</summary>

```
   = note: the `dead_code` lint ignores `-D warnings`
   Compiling futures-macro v0.3.34
     Running `CARGO=/home/runner/.rustup/toolchains/1.100.1-aarch64-unknown-linux-gnu/bin/cargo CARGO_CRATE_NAME=futures_macro CARGO_MANIFEST_DIR=/home/runner/.cargo/registry/src/index.crates.io-1949cf8c6b5b557f/futures…
' CARGO_PKG_HOMEPAGE='https://rust-lang.github.io/futures-rs' CARGO_PKG_LICENSE='MIT OR Apache-2.0' CARGO_PKG_LICENSE_FILE='' CARGO_PKG_NAME=futures-macro CARGO_PKG_README='' CARGO_PKG_REPOSITORY='https://github.com/rus…
   Compiling tokio-macros v2.7.2
     Running `CARGO=/home/runner/.rustup/toolchains/1.100.1-aarch64-unknown-linux-gnu/bin/cargo CARGO_CRATE_NAME=tokio_macros CARGO_MANIFEST_DIR=/home/runner/.cargo/registry/src/index.crates.io-1949cf8c6b5b557f/tokio-ma…
' CARGO_PKG_HOMEPAGE='https://tokio.rs' CARGO_PKG_LICENSE=MIT CARGO_PKG_LICENSE_FILE='' CARGO_PKG_NAME=tokio-macros CARGO_PKG_README=README.md CARGO_PKG_REPOSITORY='https://github.com/tokio-rs/tokio' CARGO_PKG_RUST_VERS…
##[error]The operation was canceled.
```

</details>

### CI Focused PR (`.github/workflows/ci-focused-pr.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/48543474665 — dark (conclusion: `cancelled`), 2026-12-10 12:14 UTC
- Dark since: 2026-12-08 22:30 UTC (first run of the current streak)
- Job / step: `Shipped license graphs`
- Likely cause: Canceling since a higher priority waiting request for ci-focused-pr-refs/heads/main-regressions exists

### CI Integrations (`.github/workflows/ci-integrations.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/48543474529 — dark (conclusion: `cancelled`), 2026-12-10 12:14 UTC
- Dark since: 2026-12-09 03:39 UTC (first run of the current streak)
- Job / step: `Build local integration bindings` → `Build abi3 Python wheel`
- Likely cause: Canceling since a higher priority waiting request for ci-integrations-refs/heads/main exists

<details><summary>End of the job log</summary>

```
   Compiling crossbeam-epoch v0.9.21
   Compiling tracing v0.1.44
   Compiling zeroize v1.9.2
   Compiling futures-sink v0.3.34
   Compiling regex-automata v0.4.19
   Compiling cpufeatures v0.3.1
   Compiling getrandom v0.3.4
##[error]The operation was canceled.
```

</details>

### CI Lint (`.github/workflows/ci-lint.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/48543475580 — dark (conclusion: `cancelled`), 2026-12-10 12:14 UTC
- Dark since: 2026-12-09 17:08 UTC (first run of the current streak)
- Job / step: `Toolchain baseline`
- Likely cause: Canceling since a higher priority waiting request for ci-lint-refs/heads/main exists

### CI Mobile (`.github/workflows/ci-mobile.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/48543474594 — dark (conclusion: `cancelled`), 2026-12-10 12:14 UTC
- Dark since: 2026-12-09 17:08 UTC (first run of the current streak)
- Job / step: `Android cargo check (arm64-v8a)`
- Likely cause: Canceling since a higher priority waiting request for ci-mobile-refs/heads/main exists

### CI Docs (`.github/workflows/ci-docs.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/48543475002 — dark (conclusion: `cancelled`), 2026-12-10 12:14 UTC
- Dark since: 2026-12-10 12:12 UTC (first run of the current streak)
- Job / step: `docs / Build`
- Likely cause: Canceling since a higher priority waiting request for ci-docs-refs/heads/main exists

If this is already known or expected, feel free to close. Thanks for maintaining xberg!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
