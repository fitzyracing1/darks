<!-- dark-draft: react/react -->
<!-- draft-state: ready -->
# Upstream issue draft: react/react

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/react/react/issues/new
- **Stars:** 252538 · **Generated:** 2026-12-12T00:59:08.209Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("(DevTools) Regression Tests", "(Runtime) Build and Test", "(Runtime) Release From CI")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### (DevTools) Regression Tests (`.github/workflows/devtools_regression_tests.yml`)

- Latest run on `main`: https://github.com/react/react/actions/runs/48902860617 — dark (conclusion: `failure`), 2026-12-12 00:03 UTC
- Dark since: 2026-12-08 00:03 UTC (first run of the current streak)
- Job / step: `Download base build` → `Download react-devtools artifacts for base revision`
- Likely cause: Could not download build as its conclusion was: failure

<details><summary>End of the job log</summary>

```
⠸ Downloading artifacts from GitHub for commit d1a08db8453db70462bb43f156b2b3420
3d45ca3)
⠼ Downloading artifacts from GitHub for commit d1a08db8453db70462bb43f156b2b3420
3d45ca3)
⠴ Downloading artifacts from GitHub for commit d1a08db8453db70462bb43f156b2b3420
3d45ca3)
Could not download build as its conclusion was: failure
##[error]Process completed with exit code 1.
```

</details>

### (Runtime) Build and Test (`.github/workflows/runtime_build_and_test.yml`)

- Latest run on `main`: https://github.com/react/react/actions/runs/48784510380 — dark (conclusion: `failure`), 2026-12-11 12:40 UTC
- Dark since: 2026-12-11 12:40 UTC (first run of the current streak)
- Likely cause: no cause found in annotations

### (Runtime) Release From CI (`.github/workflows/runtime_release_from_ci.yml`)

- Latest run on `main`: https://github.com/react/react/actions/runs/48823681240 — dark (conclusion: `failure`), 2026-12-11 16:19 UTC
- Dark since: 2026-12-11 16:19 UTC (first run of the current streak)
- Job / step: `Publish release` → `Stage canary artifacts`
- Likely cause: Could not download build as its conclusion was: failure

<details><summary>End of the job log</summary>

```
⠹ Downloading artifacts from GitHub for commit d1a08db8453db70462bb43f156b2b3420
3d45ca3)
⠸ Downloading artifacts from GitHub for commit d1a08db8453db70462bb43f156b2b3420
3d45ca3)
⠼ Downloading artifacts from GitHub for commit d1a08db8453db70462bb43f156b2b3420
3d45ca3)
Could not download build as its conclusion was: failure
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining react!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
