<!-- dark-draft: webpack/webpack -->
<!-- draft-state: ready -->
# Upstream issue draft: webpack/webpack

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/webpack/webpack/issues/new
- **Stars:** 66016 · **Generated:** 2026-12-31T06:43:31.490Z
- Nothing in this file has been sent anywhere.

## Skipped: upstream already tracking

- Fuzz (`.github/workflows/fuzz.yml`): [issue #24784](https://github.com/webpack/webpack/issues/24784) "Fuzz: syntax invariants"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Github Actions" workflow failing on main since 2026-12-31
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Github Actions** workflow (`.github/workflows/test.yml`) on `main` has been failing since 2026-12-31. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/webpack/webpack/actions/runs/52875658759 — dark (conclusion: `failure`), 2026-12-31 01:04 UTC
- Dark since: 2026-12-31 01:04 UTC (first run of the current streak)
- Job / step: `integration (ubuntu-latest, 16.x, a)` → `Run yarn test:integration:a --ci --cacheDirectory .jest-cache`
- Likely cause: Tests:       12 failed, 508 skipped, 82201 passed, 82721 total

<details><summary>End of the job log</summary>

```
Snapshots:   2940 passed, 2940 total
Time:        1706.193 s
Ran all test suites in 2 projects.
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
