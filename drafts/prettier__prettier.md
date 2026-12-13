<!-- dark-draft: prettier/prettier -->
<!-- draft-state: ready -->
# Upstream issue draft: prettier/prettier

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/prettier/prettier/issues/new
- **Stars:** 52810 · **Generated:** 2026-12-13T06:48:57.839Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Dev Package Test" workflow failing on main since 2026-12-13
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Dev Package Test** workflow (`.github/workflows/dev-package-test.yml`) on `main` has been failing since 2026-12-13. Here is what I saw, in case it's useful:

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

If this is already known or expected, feel free to close. Thanks for maintaining prettier!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
