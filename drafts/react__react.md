<!-- dark-draft: react/react -->
<!-- draft-state: ready -->
# Upstream issue draft: react/react

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/react/react/issues/new
- **Stars:** 251697 · **Generated:** 2026-12-30T00:49:43.865Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("(DevTools) Regression Tests", "(Runtime) Release From CI")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### (DevTools) Regression Tests (`.github/workflows/devtools_regression_tests.yml`)

- Latest run on `main`: https://github.com/react/react/actions/runs/52642099769 — dark (conclusion: `failure`), 2026-12-30 00:02 UTC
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

- Latest run on `main`: https://github.com/react/react/actions/runs/52561478305 — dark (conclusion: `failure`), 2026-12-29 16:15 UTC
- Dark since: 2026-12-23 16:15 UTC (first run of the current streak)
- Job / step: `Publish release` → `Stage canary artifacts`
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

If this is already known or expected, feel free to close. Thanks for maintaining react!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
