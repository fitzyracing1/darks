<!-- dark-draft: xberg-io/xberg -->
<!-- draft-state: ready -->
# Upstream issue draft: xberg-io/xberg

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/xberg-io/xberg/issues/new
- **Stars:** 9687 · **Generated:** 2026-12-11T01:00:55.349Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 5 workflows dark on main ("CI Rust", "CI E2E", "CI Focused PR", +2 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI Rust (`.github/workflows/ci-rust.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/48668627676 — dark (conclusion: `failure`), 2026-12-10 23:03 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Job / step: `Rust (ubuntu-24.04-arm)` → `Run tests`
- Likely cause: mismatched types (crates/xberg/src/extractors/pdf/ocr/pipeline/layer_lost_glyph_tests.rs:348)

<details><summary>End of the job log</summary>

```
       Fresh dotenvy v0.15.7
       Fresh xberg-child-test v0.0.0 (/home/runner/work/xberg/xberg/crates/xberg/tests/support/child-process)
     Running `/home/runner/work/xberg/xberg/target/debug/build/xberg/592a21e02db42bf0/out/build_script_build`
     Running `sccache /home/runner/.rustup/toolchains/1.100.1-aarch64-unknown-linux-gnu/bin/rustc --crate-name xberg_tesseract --edition=2024 crates/xberg-tesseract/src/lib.rs --error-format=json --json=diagnostic-rende…
     Running `sccache /home/runner/.rustup/toolchains/1.100.1-aarch64-unknown-linux-gnu/bin/rustc --crate-name xberg --edition=2024 crates/xberg/src/lib.rs --error-format=json --json=diagnostic-rendered-ansi,artifacts,f…
     Running `sccache /home/runner/.rustup/toolchains/1.100.1-aarch64-unknown-linux-gnu/bin/rustc --crate-name xberg --edition=2024 crates/xberg/src/lib.rs --error-format=json --json=diagnostic-rendered-ansi,artifacts,f…
error[E0308]: mismatched types
##[error]   --> crates/xberg/src/extractors/pdf/ocr/pipeline/sparse_glyph_read_review_tests.rs:153:89
```

</details>

### CI E2E (`.github/workflows/ci-e2e.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/48668627535 — dark (conclusion: `cancelled`), 2026-12-10 23:03 UTC
- Dark since: 2026-12-04 07:58 UTC (first run of the current streak)
- Job / step: `E2E (node)` → `Run e2e tests`
- Likely cause: Canceling since a higher priority waiting request for ci-e2e-refs/heads/main exists

<details><summary>End of the job log</summary>

```
   Compiling unicode-bidi v0.3.18
   Compiling unicode-properties v0.1.5
   Compiling stringprep v0.1.5
   Compiling fluent-uri v0.4.1
   Compiling transpose v0.2.3
   Compiling read-fonts v0.47.0
   Compiling candle-core v0.11.1
##[error]The operation was canceled.
```

</details>

### CI Focused PR (`.github/workflows/ci-focused-pr.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/48668627682 — dark (conclusion: `failure`), 2026-12-10 23:03 UTC
- Dark since: 2026-12-08 22:30 UTC (first run of the current streak)
- Job / step: `Focused pdf-ocr` → `Verify sparse glyph OCR with the implicit Paddle fallback enabled`
- Likely cause: mismatched types (crates/xberg/src/extractors/pdf/ocr/pipeline/first_pass_route_tests.rs:42)

<details><summary>End of the job log</summary>

```
    Finished `test` profile [unoptimized] target(s) in 0.42s
     Running tests/pdf_separation_overprint_2817.rs (target/debug/build/xberg/88ef1888e12f567b/out/pdf_separation_overprint_2817-88ef1888e12f567b)
running 1 test
test mixed_size_type0_text_keeps_the_exact_transcript_at_normal_density ... ok
test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 4 filtered out; finished in 4.29s
   Compiling xberg v1.6.0 (/home/runner/work/xberg/xberg/crates/xberg)
error[E0308]: mismatched types
##[error]   --> crates/xberg/src/extractors/pdf/ocr/pipeline/sparse_glyph_read_review_tests.rs:153:89
```

</details>

### CI Integrations (`.github/workflows/ci-integrations.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/48668627623 — dark (conclusion: `cancelled`), 2026-12-10 23:03 UTC
- Dark since: 2026-12-09 03:39 UTC (first run of the current streak)
- Job / step: `Build local integration bindings` → `Build Node package`
- Likely cause: Canceling since a higher priority waiting request for ci-integrations-refs/heads/main exists

<details><summary>End of the job log</summary>

```
   Compiling walkdir v2.5.1
   Compiling comrak v1.4.0
   Compiling schemars_derive v1.2.3
   Compiling parking_lot v0.13.0
   Compiling polyval v0.7.3
   Compiling rustfft v6.4.1
   Compiling imageproc v0.27.0
##[error]The operation was canceled.
```

</details>

### CI Lint (`.github/workflows/ci-lint.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/48668628418 — dark (conclusion: `failure`), 2026-12-10 23:03 UTC
- Dark since: 2026-12-09 17:08 UTC (first run of the current streak)
- Job / step: `validate / Validate (poly)` → `Format check`
- Likely cause: ##[start-action display=Run set -euo pipefail;id=__polylint_polylint.__run_4]

<details><summary>End of the job log</summary>

```
  pass --verbose to list every skipped file, or --format json for the full set
2 files will change.
  4,958 files checked
  1,752 files skipped: 1,751 hash-stamped generated file (pass --fix-generated to format)
                       1 markup_fmt would rewrite template-literal content in a <script> block (https://github.com/g-plane/markup_fmt/issues/280)
  81 files and 50 directories excluded by config
  219 files of unrecognized type not checked
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining xberg!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
