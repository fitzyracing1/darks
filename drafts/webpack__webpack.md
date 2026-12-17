<!-- dark-draft: webpack/webpack -->
<!-- draft-state: ready -->
# Upstream issue draft: webpack/webpack

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/webpack/webpack/issues/new
- **Stars:** 66006 · **Generated:** 2026-12-17T12:38:58.365Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("Documentation Links", "Github Actions")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Documentation Links (`.github/workflows/docs-links.yml`)

- Latest run on `main`: https://github.com/webpack/webpack/actions/runs/50050894149 — dark (conclusion: `failure`), 2026-12-17 12:17 UTC
- Dark since: 2026-12-16 17:37 UTC (first run of the current streak)
- Job / step: `docs-links` → `Check documentation links`
- Likely cause: error Command failed with exit code 1.

<details><summary>End of the job log</summary>

```
README.md:756:4: WARN HTTP 429: https://opencollective.com/webpack/backer/100/website?requireActive=false
  href="https://opencollective.com/webpack/backer/100/website?requireActive=false"
README.md:778:1: WARN HTTP 403: https://npmjs.com/package/webpack
  [npm-url]: https://npmjs.com/package/webpack
Checked 122 documents, 988 links, 660 unique HTTP URLs: 1 broken, 81 unverified.
error Command failed with exit code 1.
info Visit https://yarnpkg.com/en/docs/cli/run for documentation about this command.
##[error]Process completed with exit code 1.
```

</details>

### Github Actions (`.github/workflows/test.yml`)

- Latest run on `main`: https://github.com/webpack/webpack/actions/runs/49994349603 — dark (conclusion: `failure`), 2026-12-17 06:43 UTC
- Dark since: 2026-12-17 02:50 UTC (first run of the current streak)
- Job / step: `integration (macos-latest, 26.x)` → `Run yarn test:integration --maxWorkers=100% --ci --cacheDirectory .jest-cache`
- Likely cause: Tests:       2 failed, 355 skipped, 96408 passed, 96765 total

<details><summary>End of the job log</summary>

```
Snapshots:   3323 passed, 3323 total
Time:        2016.218 s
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
