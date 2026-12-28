<!-- dark-draft: xberg-io/xberg -->
<!-- draft-state: ready -->
# Upstream issue draft: xberg-io/xberg

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/xberg-io/xberg/issues/new
- **Stars:** 9750 · **Generated:** 2026-12-28T18:38:22.469Z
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

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/52340656374 — dark (conclusion: `cancelled`), 2026-12-28 16:49 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Job / step: `Rust (windows-latest)` → `Install system dependencies`
- Likely cause: The run was canceled by @Goldziher.

<details><summary>End of the job log</summary>

```
-- Using source at C:/xberg-vcpkg-5363acb7/buildtrees/leptonica/src/1.87.0-45d416dac5.clean
-- Using cached msys2-mingw-w64-x86_64-pkgconf-1~3.0.7-1-any.pkg.tar.zst
-- Using cached msys2-msys2-runtime-3.6.10-4-x86_64.pkg.tar.zst
-- Using msys root at C:/xberg-vcpkg-5363acb7/downloads/tools/msys2/d5586eb050429df1
-- Configuring x64-windows-static-md
-- Building x64-windows-static-md-dbg
-- Building x64-windows-static-md-rel
##[error]The operation was canceled.
```

</details>

### CI E2E (`.github/workflows/ci-e2e.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/52340656030 — dark (conclusion: `cancelled`), 2026-12-28 16:49 UTC
- Dark since: 2026-12-04 07:58 UTC (first run of the current streak)
- Job / step: `Build FFI (aarch64-unknown-linux-gnu)` → `Build FFI library`
- Likely cause: run cancelled in job "Build FFI (aarch64-unknown-linux-gnu)"

<details><summary>End of the job log</summary>

```
   Compiling minijinja v3.1.0
     Running `CARGO=/home/runner/.rustup/toolchains/1.100.1-aarch64-unknown-linux-gnu/bin/cargo CARGO_CRATE_NAME=minijinja CARGO_MANIFEST_DIR=/home/runner/.cargo/registry/src/index.crates.io-1949cf8c6b5b557f/minijinja-3…
     Running `CARGO=/home/runner/.rustup/toolchains/1.100.1-aarch64-unknown-linux-gnu/bin/cargo CARGO_CFG_FEATURE=analysis,api,api-types,archives,auto-rotate,auto-rotate-types,captioning,chunking,chunking-tokenizers,cla…
[xberg-ffi 2.0.0-rc.1] cargo:rerun-if-changed=src
[xberg-ffi 2.0.0-rc.1] cargo:rerun-if-changed=cbindgen.toml
[xberg-ffi 2.0.0-rc.1] cargo:rerun-if-env-changed=ALEF_EXPORT_GENERATED_HEADERS
     Running `CARGO=/home/runner/.rustup/toolchains/1.100.1-aarch64-unknown-linux-gnu/bin/cargo CARGO_CRATE_NAME=xberg CARGO_MANIFEST_DIR=/home/runner/work/xberg/xberg/crates/xberg CARGO_MANIFEST_PATH=/home/runner/work/…
##[error]Process completed with exit code 143.
```

</details>

### CI Integrations (`.github/workflows/ci-integrations.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/52340656258 — dark (conclusion: `cancelled`), 2026-12-28 16:49 UTC
- Dark since: 2026-12-09 03:39 UTC (first run of the current streak)
- Job / step: `Build local integration bindings` → `Build abi3 Python wheel`
- Likely cause: The run was canceled by @Goldziher.

<details><summary>End of the job log</summary>

```
   Compiling lru v0.19.2
   Compiling fs2 v0.4.3
   Compiling xberg-py v2.0.0-rc.1 (/home/runner/work/xberg/xberg/crates/xberg-py)
   Compiling similar v3.3.0
   Compiling minijinja v3.1.0
   Compiling jotdown v0.10.0
   Compiling pyo3-async-runtimes v0.30.0
##[error]The operation was canceled.
```

</details>

### CI Focused PR (`.github/workflows/ci-focused-pr.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/52340656110 — dark (conclusion: `cancelled`), 2026-12-28 16:49 UTC
- Dark since: 2026-12-16 01:17 UTC (first run of the current streak)
- Job / step: `Word check of the changed formats` → `Read the documents and compare them with the reference`
- Likely cause: The run was canceled by @Goldziher.

<details><summary>End of the job log</summary>

```
No VM guests are running outdated hypervisor (qemu) binaries on this host.
Collecting charset-normalizer==3.5.3 (from -r scripts/ci/corpus-baseline/python-requirements.txt (line 1))
  Downloading charset_normalizer-3.5.3-cp314-cp314-manylinux1_x86_64.manylinux_2_28_x86_64.manylinux_2_5_x86_64.whl.metadata (43 kB)
Downloading charset_normalizer-3.5.3-cp314-cp314-manylinux1_x86_64.manylinux_2_28_x86_64.manylinux_2_5_x86_64.whl (257 kB)
Installing collected packages: charset-normalizer
Successfully installed charset-normalizer-3.5.3
documents on disk: 3915
##[error]The operation was canceled.
```

</details>

### CI Lint (`.github/workflows/ci-lint.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/52348935498 — dark (conclusion: `cancelled`), 2026-12-28 17:35 UTC
- Dark since: 2026-12-16 22:35 UTC (first run of the current streak)
- Likely cause: run cancelled

### CI Mobile (`.github/workflows/ci-mobile.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/52348934859 — dark (conclusion: `cancelled`), 2026-12-28 17:35 UTC
- Dark since: 2026-12-26 15:13 UTC (first run of the current streak)
- Job / step: `iOS cargo check (aarch64-apple-ios-sim)`
- Likely cause: Canceling since a higher priority waiting request for ci-mobile-refs/heads/main exists

### CI Scripts (`.github/workflows/ci-scripts.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/52348934704 — dark (conclusion: `cancelled`), 2026-12-28 17:35 UTC
- Dark since: 2026-12-26 18:26 UTC (first run of the current streak)
- Job / step: `Offline caption tooling contracts`
- Likely cause: Canceling since a higher priority waiting request for ci-scripts-refs/heads/main exists

If this is already known or expected, feel free to close. Thanks for maintaining xberg!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
