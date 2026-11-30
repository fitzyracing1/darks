<!-- dark-draft: xberg-io/xberg -->
<!-- draft-state: ready -->
# Upstream issue draft: xberg-io/xberg

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/xberg-io/xberg/issues/new
- **Stars:** 9633 · **Generated:** 2026-11-30T06:58:00.847Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 7 workflows dark on main ("CI E2E", "CI Rust", "CI Integrations", +4 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI E2E (`.github/workflows/ci-e2e.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/46341812510 — dark (conclusion: `cancelled`), 2026-11-30 02:35 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Job / step: `Build FFI (aarch64-unknown-linux-gnu)` → `Build FFI library`
- Likely cause: The run was canceled by @Goldziher.

<details><summary>End of the job log</summary>

```
     Running `CARGO=/home/runner/.rustup/toolchains/1.100.0-aarch64-unknown-linux-gnu/bin/cargo CARGO_CRATE_NAME=org CARGO_MANIFEST_DIR=/home/runner/.cargo/registry/src/index.crates.io-1949cf8c6b5b557f/org-0.3.1 CARGO_M…
     Running `CARGO=/home/runner/.rustup/toolchains/1.100.0-aarch64-unknown-linux-gnu/bin/cargo CARGO_CRATE_NAME=strsim CARGO_MANIFEST_DIR=/home/runner/.cargo/registry/src/index.crates.io-1949cf8c6b5b557f/strsim-0.11.1 …
OSA, Damerau-Levenshtein, Jaro, Jaro-Winkler, and Sørensen-Dice.
' CARGO_PKG_HOMEPAGE='https://github.com/rapidfuzz/strsim-rs' CARGO_PKG_LICENSE=MIT CARGO_PKG_LICENSE_FILE='' CARGO_PKG_NAME=strsim CARGO_PKG_README=README.md CARGO_PKG_REPOSITORY='https://github.com/rapidfuzz/strsim-rs…
   Compiling similar v3.2.1
     Running `CARGO=/home/runner/.rustup/toolchains/1.100.0-aarch64-unknown-linux-gnu/bin/cargo CARGO_CRATE_NAME=similar CARGO_MANIFEST_DIR=/home/runner/.cargo/registry/src/index.crates.io-1949cf8c6b5b557f/similar-3.2.1…
     Running `CARGO=/home/runner/.rustup/toolchains/1.100.0-aarch64-unknown-linux-gnu/bin/cargo CARGO_CRATE_NAME=xberg CARGO_MANIFEST_DIR=/home/runner/work/xberg/xberg/crates/xberg CARGO_MANIFEST_PATH=/home/runner/work/…
##[error]The operation was canceled.
```

</details>

### CI Rust (`.github/workflows/ci-rust.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/46341812511 — dark (conclusion: `cancelled`), 2026-11-30 02:35 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Job / step: `Rust tract-only (no-ORT)` → `Run ./.github/actions/qualify-ocr-orientation`
- Likely cause: run cancelled in job "Rust tract-only (no-ORT)"

<details><summary>End of the job log</summary>

```
note: Some details are omitted, run with `RUST_BACKTRACE=full` for a verbose backtrace.
failures:
    implicit_pdf_ocr_keeps_its_original_warning_when_no_orientation_model_is_available
    implicit_pdf_ocr_recovers_a_low_confidence_rotated_page
    implicit_pdf_ocr_recovers_the_complete_rotated_table
test result: FAILED. 4 passed; 3 failed; 0 ignored; 0 measured; 2 filtered out; finished in 113.61s
error: test failed, to rerun pass `-p xberg --test ocr_auto_rotate`
##[error]Process completed with exit code 101.
```

</details>

### CI Integrations (`.github/workflows/ci-integrations.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/46341812480 — dark (conclusion: `cancelled`), 2026-11-30 02:35 UTC
- Dark since: 2026-11-29 09:12 UTC (first run of the current streak)
- Job / step: `Build local integration bindings` → `Build abi3 Python wheel`
- Likely cause: The run was canceled by @Goldziher.

<details><summary>End of the job log</summary>

```
   Compiling lru v0.19.2
   Compiling minijinja v3.1.0
   Compiling xberg-py v1.5.5 (/home/runner/work/xberg/xberg/crates/xberg-py)
   Compiling similar v3.2.1
   Compiling jotdown v0.10.0
   Compiling org v0.3.1
   Compiling pyo3-async-runtimes v0.30.0
##[error]The operation was canceled.
```

</details>

### Native libheif runtime qualification (`.github/workflows/ci-native-runtime.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/46300189620 — dark (conclusion: `cancelled`), 2026-11-29 19:18 UTC
- Dark since: 2026-11-29 19:12 UTC (first run of the current streak)
- Job / step: `libheif 1.23.7 ABI and real decoding`
- Likely cause: The run was canceled by @Goldziher.

### CI Docker (`.github/workflows/ci-docker.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/46300189592 — dark (conclusion: `cancelled`), 2026-11-29 19:18 UTC
- Dark since: 2026-11-29 19:18 UTC (first run of the current streak)
- Job / step: `Docker (cli)`
- Likely cause: The run was canceled by @Goldziher.

### CI Docs (`.github/workflows/ci-docs.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/46324871664 — dark (conclusion: `cancelled`), 2026-11-29 23:43 UTC
- Dark since: 2026-11-29 23:43 UTC (first run of the current streak)
- Job / step: `docs / Build` → `Lint prose`
- Likely cause: The run was canceled by @Goldziher.

<details><summary>End of the job log</summary>

```
Downloading @typescript/typescript-linux-x64@7.0.2: 0.00 B/9.66 MB
Packages: +229
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
Progress: resolved 229, reused 22, downloaded 207, added 229, done
.../esbuild@0.28.2/node_modules/esbuild postinstall$ node install.js
.../esbuild@0.28.2/node_modules/esbuild postinstall: Done
Done in 1.1s using pnpm v12.23.0
##[error]The operation was canceled.
```

</details>

### CI Pdfium Scheduled (`.github/workflows/ci-pdfium-scheduled.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/46360207440 — dark (conclusion: `failure`), 2026-11-30 05:31 UTC
- Dark since: 2026-11-30 05:31 UTC (first run of the current streak)
- Job / step: `Pinned build (macos-26)` → `Test against the pinned build`
- Likely cause: [pdfium:test] ERROR task failed

<details><summary>End of the job log</summary>

```
  |
  = note: `#[warn(linker_messages)]` on by default
  = note: the `linker_messages` lint ignores `-D warnings`
error: `xberg` (lib test) generated 1 warning
error: warnings are denied by `build.warnings` configuration
Finished in 394.29s
[pdfium:test] ERROR task failed
##[error]Process completed with exit code 101.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining xberg!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
