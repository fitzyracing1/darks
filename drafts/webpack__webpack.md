<!-- dark-draft: webpack/webpack -->
<!-- draft-state: ready -->
# Upstream issue draft: webpack/webpack

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/webpack/webpack/issues/new
- **Stars:** 66024 · **Generated:** 2026-12-13T12:43:40.955Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("Release", "Github Actions")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Release (`.github/workflows/release.yml`)

- Latest run on `main`: https://github.com/webpack/webpack/actions/runs/49107756385 — dark (conclusion: `cancelled`), 2026-12-13 12:09 UTC
- Dark since: 2026-12-13 06:22 UTC (first run of the current streak)
- Likely cause: run cancelled

### Github Actions (`.github/workflows/test.yml`)

- Latest run on `main`: https://github.com/webpack/webpack/actions/runs/49079766102 — dark (conclusion: `failure`), 2026-12-13 07:02 UTC
- Dark since: 2026-12-13 06:41 UTC (first run of the current streak)
- Job / step: `integration (macos-latest, 24.x)` → `Run yarn cover:integration --maxWorkers=100% --ci --cacheDirectory .jest-cache`
- Likely cause: Snapshots:   1 failed, 3321 passed, 3322 total

<details><summary>End of the job log</summary>

```
Snapshots:   1 failed, 3321 passed, 3322 total
Time:        1709.067 s, estimated 1857 s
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
