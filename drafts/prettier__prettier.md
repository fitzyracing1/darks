<!-- dark-draft: prettier/prettier -->
<!-- draft-state: ready -->
# Upstream issue draft: prettier/prettier

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/prettier/prettier/issues/new
- **Stars:** 52481 · **Generated:** 2026-12-01T12:54:35.103Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: "Prod" workflow getting cancelled on main since 2026-12-01
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Prod** workflow (`.github/workflows/prod-test.yml`) on `main` has been getting cancelled since 2026-12-01. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/prettier/prettier/actions/runs/46647891078 — dark (conclusion: `cancelled`), 2026-12-01 12:36 UTC
- Dark since: 2026-12-01 12:36 UTC (first run of the current streak)
- Job / step: `[Full Test]  Browser(chrome) on Linux` → `Run Tests (UMD)`
- Likely cause: Canceling since a higher priority waiting request for Prod-refs/heads/main exists

<details><summary>End of the job log</summary>

```
PASS tests/format/graphql/_errors_/type-interfaces/format.test.js
PASS tests/format/scss/_errors_/format.test.js
Test Suites: 1506 passed, 1506 total
Tests:       99430 passed, 99430 total
Snapshots:   14230 passed, 14230 total
Time:        122.777 s
Ran all test suites.
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining prettier!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
