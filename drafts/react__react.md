<!-- dark-draft: react/react -->
<!-- draft-state: ready -->
# Upstream issue draft: react/react

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/react/react/issues/new
- **Stars:** 251587 · **Generated:** 2026-12-25T18:36:20.961Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("(DevTools) Regression Tests", "(Runtime) Release From CI", "(Runtime) Build and Test")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### (DevTools) Regression Tests (`.github/workflows/devtools_regression_tests.yml`)

- Latest run on `main`: https://github.com/react/react/actions/runs/51690732767 — dark (conclusion: `failure`), 2026-12-25 00:02 UTC
- Dark since: 2026-12-20 00:02 UTC (first run of the current streak)
- Job / step: `Download base build` → `Download react-devtools artifacts for base revision`
- Likely cause: Could not download build as its conclusion was: failure

<details><summary>End of the job log</summary>

```
⠸ Downloading artifacts from GitHub for commit 599f5cd016e136d27f191af4312be13d2
0284397)
⠼ Downloading artifacts from GitHub for commit 599f5cd016e136d27f191af4312be13d2
0284397)
⠴ Downloading artifacts from GitHub for commit 599f5cd016e136d27f191af4312be13d2
0284397)
Could not download build as its conclusion was: failure
##[error]Process completed with exit code 1.
```

</details>

### (Runtime) Release From CI (`.github/workflows/runtime_release_from_ci.yml`)

- Latest run on `main`: https://github.com/react/react/actions/runs/51812861792 — dark (conclusion: `failure`), 2026-12-25 16:14 UTC
- Dark since: 2026-12-23 16:15 UTC (first run of the current streak)
- Job / step: `Publish release` → `Stage canary artifacts`
- Likely cause: Could not download build as its conclusion was: failure

<details><summary>End of the job log</summary>

```
⠙ Downloading artifacts from GitHub for commit 599f5cd016e136d27f191af4312be13d2
0284397)
⠹ Downloading artifacts from GitHub for commit 599f5cd016e136d27f191af4312be13d2
0284397)
⠸ Downloading artifacts from GitHub for commit 599f5cd016e136d27f191af4312be13d2
0284397)
Could not download build as its conclusion was: failure
##[error]Process completed with exit code 1.
```

</details>

### (Runtime) Build and Test (`.github/workflows/runtime_build_and_test.yml`)

- Latest run on `main`: https://github.com/react/react/actions/runs/51516586463 — dark (conclusion: `failure`), 2026-12-24 05:19 UTC
- Dark since: 2026-12-24 05:17 UTC (first run of the current streak)
- Job / step: `Runtime on Node 22.x (experimental, development)` → `Test the full runtime`
- Likely cause: Tests:       2 failed, 35 skipped, 7387 passed, 7424 total

<details><summary>End of the job log</summary>

```
Test Suites: 1 failed, 332 passed, 333 total
Tests:       2 failed, 35 skipped, 7387 passed, 7424 total
Snapshots:   302 passed, 302 total
Time:        443.891 s
Ran all test suites.
error Command failed with exit code 1.
info Visit https://yarnpkg.com/en/docs/cli/run for documentation about this command.
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining react!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
