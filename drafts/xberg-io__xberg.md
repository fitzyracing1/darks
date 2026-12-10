<!-- dark-draft: xberg-io/xberg -->
<!-- draft-state: ready -->
# Upstream issue draft: xberg-io/xberg

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/xberg-io/xberg/issues/new
- **Stars:** 9681 · **Generated:** 2026-12-10T06:53:06.895Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 6 workflows dark on main ("CI Rust", "CI E2E", "CI Focused PR", +3 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI Rust (`.github/workflows/ci-rust.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/48486205582 — dark (conclusion: `cancelled`), 2026-12-10 06:17 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Job / step: `Chunking scaling guard` → `Chunking pipeline tests (release)`
- Likely cause: Canceling since a higher priority waiting request for ci-rust-refs/heads/main exists

<details><summary>End of the job log</summary>

```
   Compiling strum_macros v0.28.0
   Compiling rustls-native-certs v0.8.5
   Compiling fluent-uri v0.4.1
   Compiling mime_guess v2.0.5
   Compiling tokio-rustls v0.26.6
   Compiling miniz_oxide v0.8.9
   Compiling fdeflate v0.3.7
##[error]The operation was canceled.
```

</details>

### CI E2E (`.github/workflows/ci-e2e.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/48486205655 — dark (conclusion: `cancelled`), 2026-12-10 06:17 UTC
- Dark since: 2026-12-04 07:58 UTC (first run of the current streak)
- Job / step: `Build FFI (x86_64-unknown-linux-gnu)` → `Install system dependencies`
- Likely cause: Canceling since a higher priority waiting request for ci-e2e-refs/heads/main exists

<details><summary>End of the job log</summary>

```
[ 75%] Building C object src/CMakeFiles/leptonica.dir/rbtree.c.o
[ 75%] Building C object src/CMakeFiles/leptonica.dir/readbarcode.c.o
[ 76%] Building C object src/CMakeFiles/leptonica.dir/readfile.c.o
[ 77%] Building C object src/CMakeFiles/leptonica.dir/recogbasic.c.o
[ 77%] Building C object src/CMakeFiles/leptonica.dir/recogdid.c.o
[ 78%] Building C object src/CMakeFiles/leptonica.dir/recogident.c.o
[ 78%] Building C object src/CMakeFiles/leptonica.dir/recogtrain.c.o
##[error]The operation was canceled.
```

</details>

### CI Focused PR (`.github/workflows/ci-focused-pr.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/48486205663 — dark (conclusion: `cancelled`), 2026-12-10 06:17 UTC
- Dark since: 2026-12-08 22:30 UTC (first run of the current streak)
- Job / step: `Focused nli` → `Run exact regression tests`
- Likely cause: Canceling since a higher priority waiting request for ci-focused-pr-refs/heads/main-regressions exists

<details><summary>End of the job log</summary>

```
   Compiling darling_macro v0.24.1
   Compiling urlencoding v2.1.3
   Compiling lzma-rust2 v0.15.8
   Compiling hmac-sha256 v1.1.15
   Compiling darling v0.24.1
   Compiling rand_core v0.9.5
   Compiling derive_builder_core v0.20.2
##[error]The operation was canceled.
```

</details>

### CI Integrations (`.github/workflows/ci-integrations.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/48486205614 — dark (conclusion: `cancelled`), 2026-12-10 06:17 UTC
- Dark since: 2026-12-09 03:39 UTC (first run of the current streak)
- Job / step: `Build local integration bindings` → `Build abi3 Python wheel`
- Likely cause: Canceling since a higher priority waiting request for ci-integrations-refs/heads/main exists

<details><summary>End of the job log</summary>

```
   Compiling resvg v0.51.0
   Compiling jsonschema v0.65.0
   Compiling heifer v1.3.0
   Compiling model2vec-rs v0.6.0
   Compiling liter-llm v3.0.0
   Compiling aes-gcm v0.11.1
   Compiling symphonia v0.6.1
##[error]The operation was canceled.
```

</details>

### CI Lint (`.github/workflows/ci-lint.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/48486206142 — dark (conclusion: `cancelled`), 2026-12-10 06:17 UTC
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

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/48486205682 — dark (conclusion: `cancelled`), 2026-12-10 06:17 UTC
- Dark since: 2026-12-09 17:08 UTC (first run of the current streak)
- Job / step: `iOS cargo check (aarch64-apple-ios-sim)`
- Likely cause: Canceling since a higher priority waiting request for ci-mobile-refs/heads/main exists

<details><summary>End of the job log</summary>

```
    Checking outlook-pst v1.2.0
    Checking tower-http v0.7.1
   Compiling swift-bridge-build v0.1.59
   Compiling swift-bridge-macro v0.1.59
   Compiling xberg-swift v1.6.0 (/Users/runner/work/xberg/xberg/packages/swift/rust)
    Checking swift-bridge v0.1.59
   Compiling xberg v1.6.0 (/Users/runner/work/xberg/xberg/crates/xberg)
    Finished `dev` profile [unoptimized] target(s) in 4m 59s
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining xberg!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
