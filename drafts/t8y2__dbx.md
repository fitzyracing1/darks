<!-- dark-draft: t8y2/dbx -->
<!-- draft-state: ready -->
# Upstream issue draft: t8y2/dbx

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/t8y2/dbx/issues/new
- **Stars:** 32315 · **Generated:** 2026-12-03T12:53:43.056Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow getting cancelled on main since 2026-12-02
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been getting cancelled since 2026-12-02. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/t8y2/dbx/actions/runs/47099041911 — dark (conclusion: `cancelled`), 2026-12-03 11:45 UTC
- Dark since: 2026-12-02 03:57 UTC (first run of the current streak)
- Job / step: `frontend-test (1/2)` → `Run frontend test shard`
- Likely cause: ReferenceError: displayColumnDataType is not defined (apps/desktop/src/stores/connectionStore.ts:9106)

<details><summary>End of the job log</summary>

```
 ❯ Proxy.loadTreeNodeChildren apps/desktop/src/stores/connectionStore.ts:9469:7
 ❯ apps/desktop/src/stores/__tests__/connectionStore.tableVGroups.spec.ts:624:5
⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯[3/3]⎯
 Test Files  3 failed | 1205 passed (1208)
      Tests  3 failed | 19365 passed | 1 skipped (19369)
   Start at  11:47:29
   Duration  545.51s (transform 106.78s, setup 0ms, import 744.16s, tests 901.86s, environment 213.25s)
##[error]AssertionError: fr: settings.sidebarTableDoubleClickAction: expected undefined to be type of 'string'
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining dbx!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
