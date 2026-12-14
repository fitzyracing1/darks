<!-- dark-draft: prettier/prettier -->
<!-- draft-state: ready -->
# Upstream issue draft: prettier/prettier

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/prettier/prettier/issues/new
- **Stars:** 52809 · **Generated:** 2026-12-14T07:03:35.058Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("Dev Package Test", "Prod")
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

- Latest run on `main`: https://github.com/prettier/prettier/actions/runs/49204270153 — dark (conclusion: `cancelled`), 2026-12-14 03:17 UTC
- Dark since: 2026-12-14 03:17 UTC (first run of the current streak)
- Job / step: `Node.js 14 on MacOS` → `Run Format Tests (standalone)`
- Likely cause: The job has exceeded the maximum execution time of 15m0s

<details><summary>End of the job log</summary>

```
PASS tests/format/flow/export/format.test.js
PASS tests/format/flow/class-field/format.test.js
PASS tests/format/graphql/type-extension-definition/format.test.js
PASS tests/format/flow/annotation/format.test.js
PASS tests/format/graphql/hello/format.test.js
PASS tests/format/graphql/lists/format.test.js
PASS tests/format/graphql/fragments/format.test.js
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining prettier!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
