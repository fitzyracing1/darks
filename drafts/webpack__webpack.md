<!-- dark-draft: webpack/webpack -->
<!-- draft-state: ready -->
# Upstream issue draft: webpack/webpack

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/webpack/webpack/issues/new
- **Stars:** 66007 · **Generated:** 2026-12-18T00:47:50.478Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("Github Actions", "Release")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Github Actions (`.github/workflows/test.yml`)

- Latest run on `main`: https://github.com/webpack/webpack/actions/runs/50135982503 — dark (conclusion: `failure`), 2026-12-17 19:16 UTC
- Dark since: 2026-12-17 16:58 UTC (first run of the current streak)
- Job / step: `integration (macos-latest, 22.x)` → `Run yarn test:integration --maxWorkers=100% --ci --cacheDirectory .jest-cache`
- Likely cause: Tests:       1 failed, 385 skipped, 96662 passed, 97048 total

<details><summary>End of the job log</summary>

```
Snapshots:   3308 passed, 3308 total
Time:        1775.19 s, estimated 1790 s
Ran all test suites.
error Command failed with exit code 1.
info Visit https://yarnpkg.com/en/docs/cli/run for documentation about this command.
error Command failed with exit code 1.
info Visit https://yarnpkg.com/en/docs/cli/run for documentation about this command.
##[error]Process completed with exit code 1.
```

</details>

### Release (`.github/workflows/release.yml`)

- Latest run on `main`: https://github.com/webpack/webpack/actions/runs/50189097938 — dark (conclusion: `failure`), 2026-12-18 00:05 UTC
- Dark since: 2026-12-18 00:05 UTC (first run of the current streak)
- Job / step: `trigger-documentation-update` → `Dispatch workflow`
- Likely cause: Unhandled error: HttpError: Resource not accessible by integration - https://docs.github.com/rest/actions/workflows#create-a-workflow-dispatch-event

<details><summary>End of the job log</summary>

```
      message: 'Resource not accessible by integration',
      documentation_url: 'https://docs.github.com/rest/actions/workflows#create-a-workflow-dispatch-event',
      status: '403'
    }
  },
  [cause]: undefined
}
##[error]Unhandled error: HttpError: Resource not accessible by integration - https://docs.github.com/rest/actions/workflows#create-a-workflow-dispatch-event
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining webpack!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
