<!-- dark-draft: xberg-io/xberg -->
<!-- draft-state: ready -->
# Upstream issue draft: xberg-io/xberg

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/xberg-io/xberg/issues/new
- **Stars:** 9749 · **Generated:** 2026-12-28T00:53:19.638Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 9 workflows dark on main ("CI Rust", "CI E2E", "CI Integrations", +6 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI Rust (`.github/workflows/ci-rust.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/52191561165 — dark (conclusion: `cancelled`), 2026-12-27 23:58 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Likely cause: run cancelled

### CI E2E (`.github/workflows/ci-e2e.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/52191561212 — dark (conclusion: `cancelled`), 2026-12-27 23:58 UTC
- Dark since: 2026-12-04 07:58 UTC (first run of the current streak)
- Likely cause: run cancelled

### CI Integrations (`.github/workflows/ci-integrations.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/52191561191 — dark (conclusion: `cancelled`), 2026-12-27 23:58 UTC
- Dark since: 2026-12-09 03:39 UTC (first run of the current streak)
- Likely cause: run cancelled

### CI Focused PR (`.github/workflows/ci-focused-pr.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/52191561233 — dark (conclusion: `cancelled`), 2026-12-27 23:58 UTC
- Dark since: 2026-12-16 01:17 UTC (first run of the current streak)
- Likely cause: run cancelled

### CI Lint (`.github/workflows/ci-lint.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/52191561645 — dark (conclusion: `cancelled`), 2026-12-27 23:58 UTC
- Dark since: 2026-12-16 22:35 UTC (first run of the current streak)
- Likely cause: run cancelled

### CI Mobile (`.github/workflows/ci-mobile.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/52191561169 — dark (conclusion: `cancelled`), 2026-12-27 23:58 UTC
- Dark since: 2026-12-26 15:13 UTC (first run of the current streak)
- Job / step: `iOS cargo check (aarch64-apple-ios-sim)`
- Likely cause: Canceling since a higher priority waiting request for ci-mobile-refs/heads/main exists

### CI Scripts (`.github/workflows/ci-scripts.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/52175855368 — dark (conclusion: `failure`), 2026-12-27 21:42 UTC
- Dark since: 2026-12-26 18:26 UTC (first run of the current streak)
- Job / step: `Bats on macos-26` → `Run the shell contract tests`
- Likely cause: ok 832 WASM test runner should propagate the actual wasm-pack test failure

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

### CI Docs (`.github/workflows/ci-docs.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/52191561647 — dark (conclusion: `cancelled`), 2026-12-27 23:58 UTC
- Dark since: 2026-12-27 10:42 UTC (first run of the current streak)
- Job / step: `docs / Build`
- Likely cause: Canceling since a higher priority waiting request for ci-docs-refs/heads/main exists

### CI Docker (`.github/workflows/ci-docker.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/52148822698 — dark (conclusion: `failure`), 2026-12-27 17:59 UTC
- Dark since: 2026-12-27 17:59 UTC (first run of the current streak)
- Job / step: `Docker (core)` → `Run API contract tests with schemathesis`
- Likely cause: ======================= 4 failures, 2 warnings in 1.84s ========================

<details><summary>End of the job log</summary>

```
Warnings:
  ⚠️ Missing test data: 3 operations repeatedly returned 404 responses
  ⚠️ Schema validation mismatch: 4 operations mostly rejected generated data
Test cases:
  561 generated, 4 found 4 unique failures
Seed: 51067411781997681563864760791376981865
======================= 4 failures, 2 warnings in 1.84s ========================
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining xberg!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
