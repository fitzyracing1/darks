<!-- dark-draft: webpack/webpack -->
<!-- draft-state: ready -->
# Upstream issue draft: webpack/webpack

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/webpack/webpack/issues/new
- **Stars:** 66022 · **Generated:** 2026-12-01T07:00:37.107Z
- Nothing in this file has been sent anywhere.

## Skipped: upstream already tracking

- Fuzz (`.github/workflows/fuzz.yml`): [issue #23700](https://github.com/webpack/webpack/issues/23700) "Fuzz: css syntax bug found", [issue #23699](https://github.com/webpack/webpack/issues/23699) "Fuzz: html syntax bug found"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Github Actions" workflow failing on main since 2026-12-01
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Github Actions** workflow (`.github/workflows/test.yml`) on `main` has been failing since 2026-12-01. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/webpack/webpack/actions/runs/46568221326 — dark (conclusion: `failure`), 2026-12-01 03:23 UTC
- Dark since: 2026-12-01 03:23 UTC (first run of the current streak)
- Job / step: `integration (macos-latest, 24.x)` → `Run yarn cover:integration --maxWorkers=100% --ci --cacheDirectory .jest-cache`
- Likely cause: Tests:       1 failed, 349 skipped, 91331 passed, 91681 total

<details><summary>End of the job log</summary>

```
Snapshots:   3266 passed, 3266 total
Time:        1774.572 s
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
