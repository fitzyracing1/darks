<!-- dark-draft: t8y2/dbx -->
<!-- draft-state: ready -->
# Upstream issue draft: t8y2/dbx

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/t8y2/dbx/issues/new
- **Stars:** 33112 · **Generated:** 2026-12-13T06:48:57.839Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow getting cancelled on main since 2026-12-13
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been getting cancelled since 2026-12-13. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/t8y2/dbx/actions/runs/49077082378 — dark (conclusion: `cancelled`), 2026-12-13 06:31 UTC
- Dark since: 2026-12-13 06:31 UTC (first run of the current streak)
- Job / step: `frontend-test (1/2)` → `Run frontend test shard`
- Likely cause: Canceling since a higher priority waiting request for CI-refs/heads/main exists

<details><summary>End of the job log</summary>

```
     ✓ keep-all-tabs：走 confirmDelete 后 SQL 页签仍在  1025ms
 ✓ apps/desktop/src/lib/connection/__tests__/driverCategoryDefinitions.spec.ts (9 tests) 12ms
 ✓ packages/app-tests/connectionPresentation.test.ts (11 tests) 5ms
 ✓ apps/desktop/src/components/objects/__tests__/ObjectSourceSqlPreview.spec.ts (6 tests) 755ms
 ✓ apps/desktop/src/components/sidebar/__tests__/SidebarTreeRuntimeHost.oscarImportMenu.spec.ts (2 tests) 233ms
 ✓ apps/desktop/src/components/sidebar/__tests__/ConnectionTree.stickySearchBoundary.spec.ts (10 tests) 53ms
 ✓ apps/desktop/src/lib/__tests__/query/postgresExplainPlan.spec.ts (8 tests) 12ms
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining dbx!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
