<!-- dark-draft: xberg-io/xberg -->
<!-- draft-state: ready -->
# Upstream issue draft: xberg-io/xberg

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/xberg-io/xberg/issues/new
- **Stars:** 9639 · **Generated:** 2026-12-01T12:54:35.103Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 5 workflows dark on main ("CI E2E", "CI Rust", "CI Pdfium Scheduled", +2 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI E2E (`.github/workflows/ci-e2e.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/46611176913 — dark (conclusion: `failure`), 2026-12-01 08:53 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Job / step: `E2E (swift)` → `Run e2e tests (swift, instrumented)`
- Likely cause: [swift:e2e] ERROR task failed

<details><summary>End of the job log</summary>

```
[swift] ↳ Target Platform: aarch64-unknown-linux-gnu
[swift] ✔ Test run with 0 tests in 0 suites passed after 0.001 seconds.
[swift] Note: Some test targets reported failures:
[swift]   - XbergE2ETests (XCTest)
ERROR test failed: swift — Command failed: bash scripts/e2e/run-with-mock-server.sh bash -c 'cd e2e/swift_e2e && swift test' (env: LD_LIBRARY_PATH, CRAWLBERG_ALLOW_PRIVATE_NETWORK, RUST_MIN_STACK)
ERROR Command failed: bash scripts/e2e/run-with-mock-server.sh bash -c 'cd e2e/swift_e2e && swift test' (env: LD_LIBRARY_PATH, CRAWLBERG_ALLOW_PRIVATE_NETWORK, RUST_MIN_STACK)
[swift:e2e] ERROR task failed
##[error]Process completed with exit code 1.
```

</details>

### CI Rust (`.github/workflows/ci-rust.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/46610054914 — dark (conclusion: `cancelled`), 2026-12-01 08:46 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Job / step: `Dynamic ONNX Runtime discovery`
- Likely cause: cause not readable (GET /repos/xberg-io/xberg/actions/runs/46610054914/jobs?filter=latest&per_page=5)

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

### CI Lint (`.github/workflows/ci-lint.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/46634017981 — dark (conclusion: `failure`), 2026-12-01 11:11 UTC
- Dark since: 2026-12-01 06:34 UTC (first run of the current streak)
- Job / step: `validate / Validate (poly)` → `Format check`
- Likely cause: ##[start-action display=Run set -euo pipefail;id=__polylint_polylint.__run_4]

<details><summary>End of the job log</summary>

```
  pass --verbose to list every skipped file, or --format json for the full set
1 file will change.
  4,821 files checked
  1,745 files skipped: 1,744 hash-stamped generated file (pass --fix-generated to format)
                       1 markup_fmt would rewrite template-literal content in a <script> block (https://github.com/g-plane/markup_fmt/issues/280)
  80 files and 49 directories excluded by config
  221 files of unrecognized type not checked
##[error]Process completed with exit code 1.
```

</details>

### CI Mobile (`.github/workflows/ci-mobile.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/46611176804 — dark (conclusion: `failure`), 2026-12-01 08:53 UTC
- Dark since: 2026-12-01 07:54 UTC (first run of the current streak)
- Job / step: `iOS cargo check (aarch64-apple-ios)` → `Run xberg-io/actions/setup-rust@v1`
- Likely cause: mise ERROR Run with --verbose or MISE_VERBOSE=1 for more information

<details><summary>End of the job log</summary>

```
mise ✗ github:taiki-e/cargo-llvm-cov@0.9.2  509ms · failed: lockfile entry for github:taiki-e/cargo-llvm-cov@0.9.2 on macos-arm64 locks https://github.com/taiki-e/cargo-llvm-cov/releases/download/v0.9.2/cargo-llvm-cov-a…
mise ████████████████ 1/1 · installed 0 tools · 1 failed in 511ms
mise ERROR Failed to install github:taiki-e/cargo-llvm-cov@0.9.2: lockfile entry for github:taiki-e/cargo-llvm-cov@0.9.2 on macos-arm64 locks https://github.com/taiki-e/cargo-llvm-cov/releases/download/v0.9.2/cargo-llvm…
Expected: sha256:5cd0bf7da3ccedd8cfbd7bf4eaad9083d3f1d47e6633e0c5fab2aeae3d1b2d2e
Actual:   sha256:91d63b211296b8c212b270f97cf7341fc14f454a718a54a52e03773fb4d6e714
mise ERROR Version: 2026.10.24 macos-arm64 (2026-10-30)
mise ERROR Run with --verbose or MISE_VERBOSE=1 for more information
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining xberg!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
