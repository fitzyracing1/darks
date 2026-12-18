<!-- dark-draft: webpack/webpack -->
<!-- draft-state: ready -->
# Upstream issue draft: webpack/webpack

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/webpack/webpack/issues/new
- **Stars:** 66007 · **Generated:** 2026-12-18T06:41:44.184Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Github Actions" workflow failing on main since 2026-12-17
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Github Actions** workflow (`.github/workflows/test.yml`) on `main` has been failing since 2026-12-17. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/webpack/webpack/actions/runs/50223223819 — dark (conclusion: `failure`), 2026-12-18 04:14 UTC
- Dark since: 2026-12-17 16:58 UTC (first run of the current streak)
- Job / step: `integration (macos-latest, 22.x)` → `Run yarn test:integration --maxWorkers=100% --ci --cacheDirectory .jest-cache`
- Likely cause: Tests:       1 failed, 385 skipped, 96863 passed, 97249 total

<details><summary>End of the job log</summary>

```
Tests:       1 failed, 385 skipped, 96863 passed, 97249 total
Snapshots:   3284 passed, 3284 total
Time:        1901.202 s
Ran all test suites.
error Command failed with exit code 1.
error Command failed with exit code 1.
info Visit https://yarnpkg.com/en/docs/cli/run for documentation about this command.
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining webpack!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
