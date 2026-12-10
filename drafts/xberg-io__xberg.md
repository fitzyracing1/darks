<!-- dark-draft: xberg-io/xberg -->
<!-- draft-state: ready -->
# Upstream issue draft: xberg-io/xberg

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/xberg-io/xberg/issues/new
- **Stars:** 9680 · **Generated:** 2026-12-10T01:02:44.760Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 7 workflows dark on main ("CI Rust", "CI E2E", "CI Focused PR", +4 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI Rust (`.github/workflows/ci-rust.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/48438626173 — dark (conclusion: `cancelled`), 2026-12-10 00:19 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Job / step: `Rust (windows-latest)` → `Post Install system dependencies`
- Likely cause: Canceling since a higher priority waiting request for ci-rust-refs/heads/main exists

<details><summary>End of the job log</summary>

```
running 0 tests
test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s
##[start-action display=Cache ONNX Runtime;id=__dd0b07f2-754d-4c78-8654-d8f866d76813.cache-onnx]
[warning]Path Validation Error: Path(s) specified in the action for caching do(es) not exist, hence no cache is being saved.
##[end-action id=__dd0b07f2-754d-4c78-8654-d8f866d76813.cache-onnx;outcome=success;conclusion=success;duration_ms=863]
##[start-action display=Cache boost + zlib vcpkg (Windows);id=__a3b4cbb1-c370-460e-a47c-8c9bad0f3982.cache-vcpkg-windows]
[command]"C:\Program Files\Git\usr\bin\tar.exe" --posix -cf cache.tzst --exclude cache.tzst -P -C D:/a/xberg/xberg --files-from manifest.txt --force-local --use-compress-program "zstd -T0"
##[error]The operation was canceled.
```

</details>

### CI E2E (`.github/workflows/ci-e2e.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/48438626109 — dark (conclusion: `cancelled`), 2026-12-10 00:19 UTC
- Dark since: 2026-12-04 07:58 UTC (first run of the current streak)
- Job / step: `Build FFI (x86_64-unknown-linux-gnu)` → `Build FFI library`
- Likely cause: Canceling since a higher priority waiting request for ci-e2e-refs/heads/main exists

<details><summary>End of the job log</summary>

```
' CARGO_PKG_HOMEPAGE='https://github.com/rapidfuzz/strsim-rs' CARGO_PKG_LICENSE=MIT CARGO_PKG_LICENSE_FILE='' CARGO_PKG_NAME=strsim CARGO_PKG_README=README.md CARGO_PKG_REPOSITORY='https://github.com/rapidfuzz/strsim-rs…
   Compiling org v0.3.1
     Running `CARGO=/home/runner/.rustup/toolchains/1.100.1-x86_64-unknown-linux-gnu/bin/cargo CARGO_CRATE_NAME=org CARGO_MANIFEST_DIR=/home/runner/.cargo/registry/src/index.crates.io-1949cf8c6b5b557f/org-0.3.1 CARGO_MA…
     Running `CARGO=/home/runner/.rustup/toolchains/1.100.1-x86_64-unknown-linux-gnu/bin/cargo CARGO_CFG_FEATURE=analysis,api,api-types,archives,auto-rotate,auto-rotate-types,captioning,chunking,chunking-tokenizers,clas…
[xberg-ffi 1.6.0] cargo:rerun-if-changed=src
[xberg-ffi 1.6.0] cargo:rerun-if-changed=cbindgen.toml
[xberg-ffi 1.6.0] cargo:rerun-if-env-changed=ALEF_EXPORT_GENERATED_HEADERS
##[error]The operation was canceled.
```

</details>

### CI Focused PR (`.github/workflows/ci-focused-pr.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/48438626260 — dark (conclusion: `cancelled`), 2026-12-10 00:19 UTC
- Dark since: 2026-12-08 22:30 UTC (first run of the current streak)
- Job / step: `Shipped license graphs` → `Check the third-party notice bundle is current`
- Likely cause: /home/runner/work/xberg/xberg/THIRD_PARTY_LICENSES.md is stale at line 14:

<details><summary>End of the job log</summary>

```
ok   xberg-wasm (default): 0 errors, 69 warnings, 747 licenses accepted
ok   xberg-swift (default): 0 errors, 65 warnings, 882 licenses accepted
ok   xberg-dart (default): 0 errors, 70 warnings, 882 licenses accepted
ok   xberg_nif (default): 0 errors, 64 warnings, 845 licenses accepted
ok   xberg-rb (default): 0 errors, 66 warnings, 855 licenses accepted
checked 12 graphs; 14 license exceptions, each matched by at least one graph
[notices:check] $ python3 scripts/ci/generate-notices.py --check
##[error]/home/runner/work/xberg/xberg/THIRD_PARTY_LICENSES.md is stale at line 14:
```

</details>

### CI Integrations (`.github/workflows/ci-integrations.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/48438626129 — dark (conclusion: `cancelled`), 2026-12-10 00:19 UTC
- Dark since: 2026-12-09 03:39 UTC (first run of the current streak)
- Job / step: `Build local integration bindings` → `Build abi3 Python wheel`
- Likely cause: Canceling since a higher priority waiting request for ci-integrations-refs/heads/main exists

<details><summary>End of the job log</summary>

```
   Compiling lru v0.19.2
   Compiling similar v3.2.1
   Compiling xberg-py v1.6.0 (/home/runner/work/xberg/xberg/crates/xberg-py)
   Compiling minijinja v3.1.0
   Compiling org v0.3.1
   Compiling jotdown v0.10.0
   Compiling pyo3-async-runtimes v0.30.0
##[error]The operation was canceled.
```

</details>

### CI Lint (`.github/workflows/ci-lint.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/48438626643 — dark (conclusion: `cancelled`), 2026-12-10 00:19 UTC
- Dark since: 2026-12-09 17:08 UTC (first run of the current streak)
- Job / step: `Hand-declared FFI surfaces match the emitted header` → `Verify FFI declaration checker and compare surfaces`
- Likely cause: run cancelled in job "Hand-declared FFI surfaces match the emitted header"

<details><summary>End of the job log</summary>

```
  xberg_extracted_image_height_has
  xberg_extracted_image_kind_confidence_has
  xberg_extracted_image_page_number_has
  xberg_extracted_image_width_has
Either the symbol does not exist (a real defect) or this script's header
pattern missed it (a defect in this script). Both must be resolved, not skipped.
[ffi:verify:declarations] ERROR task failed
##[error]Process completed with exit code 1.
```

</details>

### CI Mobile (`.github/workflows/ci-mobile.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/48438626177 — dark (conclusion: `failure`), 2026-12-10 00:19 UTC
- Dark since: 2026-12-09 17:08 UTC (first run of the current streak)
- Job / step: `iOS cargo check (aarch64-apple-ios-sim)` → `cargo check xberg-dart`
- Likely cause: missing fields 'auto_graphics_pages' and 'vlm_regions' in initializer of 'LayoutDetectionConfig' (packages/dart/rust/src/frb_generated.rs:21424)

<details><summary>End of the job log</summary>

```
   Compiling delegate-attr v0.3.1
    Checking fs2 v0.4.3
    Checking org v0.3.1
    Checking similar v3.2.1
   Compiling xberg-dart v1.6.0 (/Users/runner/work/xberg/xberg/packages/dart/rust)
    Checking jotdown v0.10.0
error[E0063]: missing fields `auto_graphics_pages` and `vlm_regions` in initializer of `LayoutDetectionConfig`
##[error]     --> packages/dart/rust/src/frb_generated.rs:21424:16
```

</details>

### CI Docker (`.github/workflows/ci-docker.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/48438626353 — dark (conclusion: `cancelled`), 2026-12-10 00:19 UTC
- Dark since: 2026-12-09 17:08 UTC (first run of the current streak)
- Job / step: `Docker (core)` → `Build Docker image`
- Likely cause: Canceling since a higher priority waiting request for ci-docker-refs/heads/main exists

<details><summary>End of the job log</summary>

```
#34 842.4 warning: xberg-pdfium-render@1.6.0: xberg-pdfium-render: no PDFIUM_STATIC_LIB_PATH or PDFIUM_DYNAMIC_LIB_PATH set; this build will compile but cannot load libpdfium at runtime unless one is present on the syst…
#34 842.4    Compiling vecmath v1.0.0
#34 842.5    Compiling wyz v0.5.1
#34 845.1    Compiling aws-sigv4 v1.7.0
#34 846.4    Compiling memchr-n v0.1.10
#34 849.1    Compiling v_escape-base v1.0.0
#34 849.1    Compiling candle-transformers v0.11.1
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining xberg!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
