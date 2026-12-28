<!-- dark-draft: xberg-io/xberg -->
<!-- draft-state: ready -->
# Upstream issue draft: xberg-io/xberg

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/xberg-io/xberg/issues/new
- **Stars:** 9749 · **Generated:** 2026-12-28T12:40:59.302Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 10 workflows dark on main ("CI Rust", "CI E2E", "CI Integrations", +7 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI Rust (`.github/workflows/ci-rust.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/52281928124 — dark (conclusion: `cancelled`), 2026-12-28 11:06 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Likely cause: run cancelled

### CI E2E (`.github/workflows/ci-e2e.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/52281928241 — dark (conclusion: `cancelled`), 2026-12-28 11:06 UTC
- Dark since: 2026-12-04 07:58 UTC (first run of the current streak)
- Job / step: `Build FFI (aarch64-unknown-linux-gnu)` → `Build FFI library`
- Likely cause: The run was canceled by @Goldziher.

<details><summary>End of the job log</summary>

```
   Compiling minijinja v3.1.0
     Running `CARGO=/home/runner/.rustup/toolchains/1.100.1-aarch64-unknown-linux-gnu/bin/cargo CARGO_CRATE_NAME=minijinja CARGO_MANIFEST_DIR=/home/runner/.cargo/registry/src/index.crates.io-1949cf8c6b5b557f/minijinja-3…
     Running `CARGO=/home/runner/.rustup/toolchains/1.100.1-aarch64-unknown-linux-gnu/bin/cargo CARGO_CFG_FEATURE=analysis,api,api-types,archives,auto-rotate,auto-rotate-types,captioning,chunking,chunking-tokenizers,cla…
[xberg-ffi 2.0.0-rc.1] cargo:rerun-if-changed=src
[xberg-ffi 2.0.0-rc.1] cargo:rerun-if-changed=cbindgen.toml
[xberg-ffi 2.0.0-rc.1] cargo:rerun-if-env-changed=ALEF_EXPORT_GENERATED_HEADERS
     Running `CARGO=/home/runner/.rustup/toolchains/1.100.1-aarch64-unknown-linux-gnu/bin/cargo CARGO_CRATE_NAME=xberg CARGO_MANIFEST_DIR=/home/runner/work/xberg/xberg/crates/xberg CARGO_MANIFEST_PATH=/home/runner/work/…
##[error]The operation was canceled.
```

</details>

### CI Integrations (`.github/workflows/ci-integrations.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/52281928264 — dark (conclusion: `cancelled`), 2026-12-28 11:06 UTC
- Dark since: 2026-12-09 03:39 UTC (first run of the current streak)
- Job / step: `Build local integration bindings` → `Build abi3 Python wheel`
- Likely cause: The run was canceled by @Goldziher.

<details><summary>End of the job log</summary>

```
   Compiling lru v0.19.2
   Compiling fs2 v0.4.3
   Compiling similar v3.3.0
   Compiling minijinja v3.1.0
   Compiling jotdown v0.10.0
   Compiling xberg-py v2.0.0-rc.1 (/home/runner/work/xberg/xberg/crates/xberg-py)
   Compiling pyo3-async-runtimes v0.30.0
##[error]The operation was canceled.
```

</details>

### CI Focused PR (`.github/workflows/ci-focused-pr.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/52281928215 — dark (conclusion: `cancelled`), 2026-12-28 11:06 UTC
- Dark since: 2026-12-16 01:17 UTC (first run of the current streak)
- Job / step: `Word check of the changed formats` → `Build the release CLI`
- Likely cause: The run was canceled by @Goldziher.

<details><summary>End of the job log</summary>

```
   Compiling lru v0.19.2
   Compiling fs2 v0.4.3
   Compiling minijinja v3.1.0
   Compiling similar v3.3.0
   Compiling xberg-cli v2.0.0-rc.1 (/home/runner/work/xberg/xberg/crates/xberg-cli)
   Compiling jotdown v0.10.0
   Compiling clap_complete v4.6.12
##[error]The operation was canceled.
```

</details>

### CI Lint (`.github/workflows/ci-lint.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/52281928781 — dark (conclusion: `cancelled`), 2026-12-28 11:06 UTC
- Dark since: 2026-12-16 22:35 UTC (first run of the current streak)
- Job / step: `Benchmark script regressions` → `Validate benchmark scripts`
- Likely cause: run cancelled in job "Benchmark script regressions"

<details><summary>End of the job log</summary>

```
 Downloaded lxml
   Building odfpy==1.4.1
... Downloaded pillow
............................................................error: No interpreter found for Python 3.13 in search path
hint: A managed Python download is available for Python 3.13, but the Python preference is set to 'only system'
Finished in 786.6ms
[benchmark:validate:language-sidecar] ERROR task failed
##[error]Process completed with exit code 2.
```

</details>

### CI Mobile (`.github/workflows/ci-mobile.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/52281928173 — dark (conclusion: `cancelled`), 2026-12-28 11:06 UTC
- Dark since: 2026-12-26 15:13 UTC (first run of the current streak)
- Job / step: `iOS cargo check (aarch64-apple-ios)` → `cargo check xberg-dart`
- Likely cause: Canceling since a higher priority waiting request for ci-mobile-refs/heads/main exists

<details><summary>End of the job log</summary>

```
    Checking miniz_oxide v0.8.9
    Checking fdeflate v0.3.7
   Compiling async-trait v0.1.95
   Compiling same-file v1.0.6
    Checking dyn-clone v1.0.20
    Checking jiff-core v1.1.1
    Checking option-ext v0.2.0
##[error]The operation was canceled.
```

</details>

### CI Scripts (`.github/workflows/ci-scripts.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/52278842958 — dark (conclusion: `cancelled`), 2026-12-28 10:46 UTC
- Dark since: 2026-12-26 18:26 UTC (first run of the current streak)
- Job / step: `Bats on ubuntu-latest`
- Likely cause: The run was canceled by @Goldziher.

### CI Docs (`.github/workflows/ci-docs.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/52281706691 — dark (conclusion: `cancelled`), 2026-12-28 11:05 UTC
- Dark since: 2026-12-27 10:42 UTC (first run of the current streak)
- Job / step: `docs / Build`
- Likely cause: The run was canceled by @Goldziher.

### CI Pdfium Scheduled (`.github/workflows/ci-pdfium-scheduled.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/52232041049 — dark (conclusion: `failure`), 2026-12-28 05:30 UTC
- Dark since: 2026-12-28 05:30 UTC (first run of the current streak)
- Job / step: `Pinned build (ubuntu-latest)` → `Test against the pinned build`
- Likely cause: function 'text_under_full_page_picture' is never used (crates/xberg/src/pdf/scan_detect.rs:260)

<details><summary>End of the job log</summary>

```
   Compiling dotenvy v0.15.7
   Compiling pastey v0.2.4
   Compiling xberg-child-test v0.0.0 (/home/runner/work/xberg/xberg/crates/xberg/tests/support/child-process)
   Compiling jotdown v0.10.0
   Compiling jpeg-encoder v0.7.1
   Compiling hex v0.4.3
error: function `text_under_full_page_picture` is never used
##[error]   --> crates/xberg/src/pdf/scan_detect.rs:260:15
```

</details>

### CI NLI Advisories (`.github/workflows/ci-nli-advisories.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/52236235429 — dark (conclusion: `failure`), 2026-12-28 06:02 UTC
- Dark since: 2026-12-28 06:02 UTC (first run of the current streak)
- Job / step: `audit` → `Check current advisories against the leaf lock`
- Likely cause: [nli:audit] ERROR task failed

<details><summary>End of the job log</summary>

```
2026-12-28 07:22:00 [ERROR] failed to fetch crates:     Updating crates.io index
error: cannot update the lock file /home/runner/work/xberg/xberg/tools/benchmark-harness/nli_qualification/Cargo.lock because --locked was passed to prevent this
help: to generate the lock file without accessing the network, remove the --locked flag and use --offline instead.
2026-12-28 07:22:00 [ERROR] `cargo metadata` exited with an error:     Updating crates.io index
error: cannot update the lock file /home/runner/work/xberg/xberg/tools/benchmark-harness/nli_qualification/Cargo.lock because --locked was passed to prevent this
help: to generate the lock file without accessing the network, remove the --locked flag and use --offline instead.
[nli:audit] ERROR task failed
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining xberg!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
