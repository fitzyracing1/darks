<!-- dark-draft: webpack/webpack -->
<!-- draft-state: ready -->
# Upstream issue draft: webpack/webpack

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/webpack/webpack/issues/new
- **Stars:** 66007 · **Generated:** 2026-12-17T06:42:03.659Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("Documentation Links", "Github Actions")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Documentation Links (`.github/workflows/docs-links.yml`)

- Latest run on `main`: https://github.com/webpack/webpack/actions/runs/49861455777 — dark (conclusion: `failure`), 2026-12-16 17:37 UTC
- Dark since: 2026-12-16 17:37 UTC (first run of the current streak)
- Job / step: `docs-links` → `Check documentation links`
- Likely cause: README.md:740:4: ERROR HTTP 404: https://opencollective.com/webpack/backer/84/website?requireActive=false

<details><summary>End of the job log</summary>

```
README.md:756:4: WARN HTTP 429: https://opencollective.com/webpack/backer/100/website?requireActive=false
  href="https://opencollective.com/webpack/backer/100/website?requireActive=false"
README.md:778:1: WARN HTTP 403: https://npmjs.com/package/webpack
  [npm-url]: https://npmjs.com/package/webpack
Checked 122 documents, 988 links, 660 unique HTTP URLs: 1 broken, 79 unverified.
error Command failed with exit code 1.
info Visit https://yarnpkg.com/en/docs/cli/run for documentation about this command.
##[error]Process completed with exit code 1.
```

</details>

### Github Actions (`.github/workflows/test.yml`)

- Latest run on `main`: https://github.com/webpack/webpack/actions/runs/49962614412 — dark (conclusion: `failure`), 2026-12-17 02:50 UTC
- Dark since: 2026-12-17 02:50 UTC (first run of the current streak)
- Job / step: `integration (macos-latest, 22.x)` → `Run yarn test:integration --maxWorkers=100% --ci --cacheDirectory .jest-cache`
- Likely cause: Tests:       2 failed, 385 skipped, 96285 passed, 96672 total

<details><summary>End of the job log</summary>

```
Tests:       2 failed, 385 skipped, 96285 passed, 96672 total
Snapshots:   3323 passed, 3323 total
Time:        1900.154 s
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
