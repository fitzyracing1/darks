<!-- dark-draft: webpack/webpack -->
<!-- draft-state: ready -->
# Upstream issue draft: webpack/webpack

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/webpack/webpack/issues/new
- **Stars:** 66021 · **Generated:** 2026-11-30T12:45:28.557Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("Fuzz", "Github Actions")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Fuzz (`.github/workflows/fuzz.yml`)

- Latest run on `main`: https://github.com/webpack/webpack/actions/runs/46347671720 — dark (conclusion: `failure`), 2026-11-30 03:32 UTC
- Dark since: 2026-11-30 03:32 UTC (first run of the current streak)
- Job / step: `fuzz (css)` → `Fuzz css`
- Likely cause: Tests:       1 failed, 1 total

<details><summary>End of the job log</summary>

```
Test Suites: 1 failed, 1 total
Tests:       1 failed, 1 total
Snapshots:   0 total
Time:        6.231 s
Ran all test suites matching unitCases/css/fuzz.
error Command failed with exit code 1.
info Visit https://yarnpkg.com/en/docs/cli/run for documentation about this command.
##[error]Process completed with exit code 1.
```

</details>

### Github Actions (`.github/workflows/test.yml`)

- Latest run on `main`: https://github.com/webpack/webpack/actions/runs/46387620952 — dark (conclusion: `failure`), 2026-11-30 09:07 UTC
- Dark since: 2026-11-30 09:07 UTC (first run of the current streak)
- Job / step: `runtimes (deno)` → `Run yarn test:deno --maxWorkers=100% --ci`
- Likely cause: Tests:       1 failed, 26349 skipped, 228051 passed, 254401 total

<details><summary>End of the job log</summary>

```
Snapshots:   113887 passed, 113887 total
Time:        1335.477 s
Ran all test suites.
error Command failed with exit code 1.
info Visit https://yarnpkg.com/en/docs/cli/run for documentation about this command.
error Command failed with exit code 1.
info Visit https://yarnpkg.com/en/docs/cli/run for documentation about this command.
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining webpack!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
