<!-- dark-draft: prettier/prettier -->
<!-- draft-state: ready -->
# Upstream issue draft: prettier/prettier

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/prettier/prettier/issues/new
- **Stars:** 52817 · **Generated:** 2026-12-16T18:33:46.139Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("Dev Package Test", "Prod", "Dev")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Dev Package Test (`.github/workflows/dev-package-test.yml`)

- Latest run on `main`: https://github.com/prettier/prettier/actions/runs/49044732778 — dark (conclusion: `failure`), 2026-12-13 00:16 UTC
- Dark since: 2026-12-13 00:16 UTC (first run of the current streak)
- Job / step: `Test with yarn` → `Run Tests`
- Likely cause: Snapshots:   1 failed, 14726 passed, 14727 total

<details><summary>End of the job log</summary>

```
Test Suites: 1 failed, 1618 passed, 1619 total
Tests:       1 failed, 5 skipped, 34660 passed, 34666 total
Snapshots:   1 failed, 14726 passed, 14727 total
Time:        200.7 s
Ran all test suites.
Removing installed Prettier:
 - /tmp/e300022c31731958610f5693fccb873b DONE
##[error]Process completed with exit code 1.
```

</details>

### Prod (`.github/workflows/prod-test.yml`)

- Latest run on `main`: https://github.com/prettier/prettier/actions/runs/49789086784 — dark (conclusion: `cancelled`), 2026-12-16 11:46 UTC
- Dark since: 2026-12-16 11:34 UTC (first run of the current streak)
- Likely cause: run cancelled

### Dev (`.github/workflows/dev-test.yml`)

- Latest run on `main`: https://github.com/prettier/prettier/actions/runs/49789086599 — dark (conclusion: `cancelled`), 2026-12-16 11:46 UTC
- Dark since: 2026-12-16 11:34 UTC (first run of the current streak)
- Likely cause: run cancelled

If this is already known or expected, feel free to close. Thanks for maintaining prettier!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
