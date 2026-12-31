<!-- dark-draft: webpack/webpack -->
<!-- draft-state: ready -->
# Upstream issue draft: webpack/webpack

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/webpack/webpack/issues/new
- **Stars:** 66018 · **Generated:** 2026-12-31T12:37:59.785Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("Github Actions", "Fuzz")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Github Actions (`.github/workflows/test.yml`)

- Latest run on `main`: https://github.com/webpack/webpack/actions/runs/52925181756 — dark (conclusion: `failure`), 2026-12-31 07:40 UTC
- Dark since: 2026-12-31 01:04 UTC (first run of the current streak)
- Job / step: `unit` → `Run Node.js reference tests`
- Likely cause: Tests:       1 failed, 113 passed, 114 total

<details><summary>End of the job log</summary>

```
Snapshots:   0 total
Time:        5.756 s, estimated 9 s
Ran all test suites.
error Command failed with exit code 1.
info Visit https://yarnpkg.com/en/docs/cli/run for documentation about this command.
error Command failed with exit code 1.
info Visit https://yarnpkg.com/en/docs/cli/run for documentation about this command.
##[error]Process completed with exit code 1.
```

</details>

### Fuzz (`.github/workflows/fuzz.yml`)

- Latest run on `main`: https://github.com/webpack/webpack/actions/runs/52894125778 — dark (conclusion: `failure`), 2026-12-31 03:28 UTC
- Dark since: 2026-12-31 03:28 UTC (first run of the current streak)
- Job / step: `fuzz (javascript-programs)` → `Fuzz javascript-programs`
- Likely cause: Tests:       2 failed, 4 passed, 6 total

<details><summary>End of the job log</summary>

```
Snapshots:   0 total
Time:        1314.189 s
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
