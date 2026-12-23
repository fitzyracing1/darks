<!-- dark-draft: xberg-io/xberg -->
<!-- draft-state: ready -->
# Upstream issue draft: xberg-io/xberg

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/xberg-io/xberg/issues/new
- **Stars:** 9735 · **Generated:** 2026-12-23T18:36:51.411Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 7 workflows dark on main ("CI Rust", "CI E2E", "CI Integrations", +4 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI Rust (`.github/workflows/ci-rust.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51401440021 — dark (conclusion: `cancelled`), 2026-12-23 18:01 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Job / step: `Rust tract-only (no-ORT)` → `Run ./.github/actions/qualify-ocr-orientation`
- Likely cause: Canceling since a higher priority waiting request for ci-rust-refs/heads/main exists

<details><summary>End of the job log</summary>

```
##[start-action display=Qualify implicit cached orientation recovery;id=__self_4.__run]
   Compiling xberg v2.0.0 (/home/runner/work/xberg/xberg/crates/xberg)
    Finished `test` profile [unoptimized] target(s) in 1m 27s
     Running tests/ocr_auto_rotate.rs (target/debug/build/xberg/63c9277459aefdcd/out/ocr_auto_rotate-63c9277459aefdcd)
    Finished `test` profile [unoptimized] target(s) in 0.33s
     Running tests/ocr_auto_rotate.rs (target/debug/build/xberg/63c9277459aefdcd/out/ocr_auto_rotate-63c9277459aefdcd)
running 8 tests
##[error]The operation was canceled.
```

</details>

### CI E2E (`.github/workflows/ci-e2e.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51401439970 — dark (conclusion: `cancelled`), 2026-12-23 18:01 UTC
- Dark since: 2026-12-04 07:58 UTC (first run of the current streak)
- Job / step: `Build FFI (x86_64-unknown-linux-gnu)` → `Build FFI library`
- Likely cause: Canceling since a higher priority waiting request for ci-e2e-refs/heads/main exists

<details><summary>End of the job log</summary>

```
[xberg-tesseract 2.0.0] [100%] Building CXX object CMakeFiles/libtesseract.dir/src/wordrec/wordclass.cpp.o
[xberg-tesseract 2.0.0] /usr/bin/g++ -DCMAKE_BUILD -DHAVE_AVX -DHAVE_AVX2 -DHAVE_AVX512F -DHAVE_CONFIG_H -DHAVE_FMA -DHAVE_SSE4_1 -DOPENMP_SIMD -D_SILENCE_STDEXT_HASH_DEPRECATION_WARNINGS=1 -I/home/runner/work/xberg/xbe…
[xberg-tesseract 2.0.0] [100%] Building CXX object CMakeFiles/libtesseract.dir/src/wordrec/wordrec.cpp.o
[xberg-tesseract 2.0.0] /usr/bin/g++ -DCMAKE_BUILD -DHAVE_AVX -DHAVE_AVX2 -DHAVE_AVX512F -DHAVE_CONFIG_H -DHAVE_FMA -DHAVE_SSE4_1 -DOPENMP_SIMD -D_SILENCE_STDEXT_HASH_DEPRECATION_WARNINGS=1 -I/home/runner/work/xberg/xbe…
[xberg-tesseract 2.0.0] [100%] Linking CXX static library libtesseract.a
[xberg-tesseract 2.0.0] /usr/local/bin/cmake -P CMakeFiles/libtesseract.dir/cmake_clean_target.cmake
[xberg-tesseract 2.0.0] /usr/local/bin/cmake -E cmake_link_script CMakeFiles/libtesseract.dir/link.txt --verbose=1
##[error]The operation was canceled.
```

</details>

### CI Integrations (`.github/workflows/ci-integrations.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51401439944 — dark (conclusion: `cancelled`), 2026-12-23 18:01 UTC
- Dark since: 2026-12-09 03:39 UTC (first run of the current streak)
- Job / step: `Build local integration bindings` → `Build abi3 Python wheel`
- Likely cause: Canceling since a higher priority waiting request for ci-integrations-refs/heads/main exists

<details><summary>End of the job log</summary>

```
   Compiling rusqlite v0.44.0
   Compiling mathemascii v0.4.0
   Compiling calamine v0.40.0
   Compiling crawlberg v2.1.1
   Compiling biblatex v0.12.0
   Compiling xberg-native-pdf v2.0.0 (/home/runner/work/xberg/xberg/crates/xberg-native-pdf)
   Compiling moka v0.12.16
##[error]The operation was canceled.
```

</details>

### CI Focused PR (`.github/workflows/ci-focused-pr.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51401440232 — dark (conclusion: `cancelled`), 2026-12-23 18:01 UTC
- Dark since: 2026-12-16 01:17 UTC (first run of the current streak)
- Job / step: `Word check of the changed formats` → `Run ./.github/actions/install-system-deps`
- Likely cause: Canceling since a higher priority waiting request for ci-focused-pr-refs/heads/main-regressions exists

<details><summary>End of the job log</summary>

```
Get:24 http://azure.archive.ubuntu.com/ubuntu resolute-updates/main amd64v3 libattr1-dev amd64 1:2.5.2-4ubuntu0.1 [23.1 kB]
Get:25 http://azure.archive.ubuntu.com/ubuntu resolute/main amd64v3 libacl1-dev amd64 2.3.2-2 [78.6 kB]
Get:26 http://azure.archive.ubuntu.com/ubuntu resolute-updates/main amd64v3 libbz2-dev amd64 1.0.8-6ubuntu0.1 [37.2 kB]
Get:27 http://azure.archive.ubuntu.com/ubuntu resolute/main amd64v3 libext2fs-dev amd64 1.47.2-3ubuntu4 [308 kB]
Get:28 http://azure.archive.ubuntu.com/ubuntu resolute/main amd64v3 nettle-dev amd64 3.10.2-1 [1178 kB]
Get:29 http://azure.archive.ubuntu.com/ubuntu resolute-updates/main amd64v3 libarchive-dev amd64 3.8.5-1ubuntu2.4 [610 kB]
Get:30 http://azure.archive.ubuntu.com/ubuntu resolute/main amd64v3 libboost1.90-dev amd64 1.90.0-6ubuntu1 [11.5 MB]
##[error]The operation was canceled.
```

</details>

### CI Lint (`.github/workflows/ci-lint.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51401440713 — dark (conclusion: `failure`), 2026-12-23 18:01 UTC
- Dark since: 2026-12-16 22:35 UTC (first run of the current streak)
- Job / step: `Hand-declared FFI surfaces match the emitted header` → `Verify FFI declaration checker and compare surfaces`
- Likely cause: [ffi:verify:declarations] ERROR task failed

<details><summary>End of the job log</summary>

```
WAIVED  [java] xberg_ocr_backend_supports_language_for: return -- header `int32_t` vs java `JAVA_LONG`  [waived: GH#1597 -- int32_t return declared JAVA_LONG]
WAIVED  [java] xberg_registry_is_empty: return -- header `int32_t` vs java `JAVA_LONG`  [waived: GH#1597 -- int32_t return declared JAVA_LONG]
WAIVED  [java] xberg_registry_sample_bytes: return -- header `int32_t` vs java `JAVA_LONG`  [waived: GH#1595 -- bytes-returning fn rendered with the string template]
WAIVED  [java] xberg_verify_excerpt: return -- header `int32_t` vs java `JAVA_LONG`  [waived: GH#1597 -- int32_t return declared JAVA_LONG]
FATAL: 1 declaration/header disagreement(s):
  [java] xberg_append_polygon_annotations: return -- header `int32_t` vs java `JAVA_LONG`
[ffi:verify:declarations] ERROR task failed
##[error]Process completed with exit code 1.
```

</details>

### CI Scripts (`.github/workflows/ci-scripts.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51324672343 — dark (conclusion: `failure`), 2026-12-23 11:48 UTC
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

### CI Mobile (`.github/workflows/ci-mobile.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51401440156 — dark (conclusion: `cancelled`), 2026-12-23 18:01 UTC
- Dark since: 2026-12-23 17:55 UTC (first run of the current streak)
- Job / step: `iOS cargo check (aarch64-apple-ios-sim)` → `cargo check xberg-swift`
- Likely cause: Canceling since a higher priority waiting request for ci-mobile-refs/heads/main exists

<details><summary>End of the job log</summary>

```
   Compiling swift-bridge-build v0.1.59
    Checking xberg-model2vec v2.0.0 (/Users/runner/work/xberg/xberg/vendored/model2vec-rs)
    Checking tower-http v0.7.1
    Checking outlook-pst v1.2.0
   Compiling xberg-swift v2.0.0 (/Users/runner/work/xberg/xberg/packages/swift/rust)
   Compiling swift-bridge-macro v0.1.59
    Checking swift-bridge v0.1.59
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining xberg!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
