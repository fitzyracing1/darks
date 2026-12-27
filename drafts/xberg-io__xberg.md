<!-- dark-draft: xberg-io/xberg -->
<!-- draft-state: ready -->
# Upstream issue draft: xberg-io/xberg

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/xberg-io/xberg/issues/new
- **Stars:** 9743 · **Generated:** 2026-12-27T06:41:00.095Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Skipped: upstream already tracking

- CI Corpus Baseline (`.github/workflows/ci-corpus-baseline.yaml`): [issue #5098](https://github.com/xberg-io/xberg/issues/5098) "bug(rst): 1 RST document loses words", [issue #5028](https://github.com/xberg-io/xberg/issues/5028) "bug(pdf): 10 PDF documents lose words", [issue #5097](https://github.com/xberg-io/xberg/issues/5097) "bug(pdf): 15 PDF documents lose words"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: 9 workflows dark on main ("CI Rust", "CI E2E", "CI Integrations", +6 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI Rust (`.github/workflows/ci-rust.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/52064835049 — dark (conclusion: `cancelled`), 2026-12-27 05:48 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Likely cause: run cancelled

### CI E2E (`.github/workflows/ci-e2e.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/52061228777 — dark (conclusion: `cancelled`), 2026-12-27 05:12 UTC
- Dark since: 2026-12-04 07:58 UTC (first run of the current streak)
- Likely cause: run cancelled

### CI Integrations (`.github/workflows/ci-integrations.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/52064835050 — dark (conclusion: `cancelled`), 2026-12-27 05:48 UTC
- Dark since: 2026-12-09 03:39 UTC (first run of the current streak)
- Likely cause: run cancelled

### CI Focused PR (`.github/workflows/ci-focused-pr.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/52064835059 — dark (conclusion: `cancelled`), 2026-12-27 05:48 UTC
- Dark since: 2026-12-16 01:17 UTC (first run of the current streak)
- Likely cause: run cancelled

### CI Lint (`.github/workflows/ci-lint.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/52064835584 — dark (conclusion: `cancelled`), 2026-12-27 05:48 UTC
- Dark since: 2026-12-16 22:35 UTC (first run of the current streak)
- Likely cause: run cancelled

### CI Docker (`.github/workflows/ci-docker.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/52004229210 — dark (conclusion: `cancelled`), 2026-12-26 20:28 UTC
- Dark since: 2026-12-26 14:36 UTC (first run of the current streak)
- Job / step: `Docker (full)` → `Free disk space`
- Likely cause: The run was canceled by @Goldziher.

<details><summary>End of the job log</summary>

```
Removing php8.5-gd (8.5.4-0ubuntu1.8) ...
Removing php8.5-gmp (8.5.4-0ubuntu1.8) ...
Removing php8.5-memcached (3.4.0-0ubuntu1) ...
Removing php8.5-igbinary (3.2.16-4ubuntu1) ...
Removing php8.5-imagick (3.8.0-3ubuntu1) ...
Removing php8.5-interbase (8.5.4-0ubuntu1.8) ...
Removing php8.5-intl (8.5.4-0ubuntu1.8) ...
##[error]The operation was canceled.
```

</details>

### CI Mobile (`.github/workflows/ci-mobile.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/52064835096 — dark (conclusion: `cancelled`), 2026-12-27 05:48 UTC
- Dark since: 2026-12-26 15:13 UTC (first run of the current streak)
- Job / step: `iOS cargo check (aarch64-apple-ios-sim)` → `cargo check xberg-dart`
- Likely cause: Canceling since a higher priority waiting request for ci-mobile-refs/heads/main exists

<details><summary>End of the job log</summary>

```
    Checking tract-onnx-opl v0.23.12
    Checking nalgebra v0.35.0
    Checking filtra_core v0.1.1
   Compiling block-buffer v0.10.4
    Checking cbc v0.2.1
    Checking tract-hir v0.23.12
    Checking gemm-c64 v0.19.0
##[error]The operation was canceled.
```

</details>

### CI Scripts (`.github/workflows/ci-scripts.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/52061228674 — dark (conclusion: `cancelled`), 2026-12-27 05:12 UTC
- Dark since: 2026-12-26 18:26 UTC (first run of the current streak)
- Job / step: `Bats on macos-26` → `Run the shell contract tests`
- Likely cause: run cancelled in job "Bats on macos-26"

<details><summary>End of the job log</summary>

```
ok 831 WASM test runner should reject a failing executed POSIX probe rather than only checking the binary exists
ok 832 WASM test runner should propagate the actual wasm-pack test failure
The following warnings were encountered during tests:
BW02: Using flags on `run` requires at least BATS_VERSION=1.5.0. Use `bats_require_minimum_version 1.5.0` to fix this message.
      (from function `bats_warn_minimum_guaranteed_version' in file /Users/runner/work/_temp/bats/bats-core-1.14.0/lib/bats-core/warnings.bash, line 32,
       from function `run' in file /Users/runner/work/_temp/bats/bats-core-1.14.0/lib/bats-core/test_functions.bash, line 359,
       in test file scripts/tests/bats/benchmark_liteparse.bats, line 26)
##[error]Process completed with exit code 1.
```

</details>

### AI-Rulez validation (`.github/workflows/ai-rulez-validation.yml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/52004229801 — dark (conclusion: `cancelled`), 2026-12-26 20:28 UTC
- Dark since: 2026-12-26 20:28 UTC (first run of the current streak)
- Job / step: `validate / Validate AI-Rulez`
- Likely cause: The run was canceled by @Goldziher.

If this is already known or expected, feel free to close. Thanks for maintaining xberg!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
