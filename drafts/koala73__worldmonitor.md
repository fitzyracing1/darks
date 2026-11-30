<!-- dark-draft: koala73/worldmonitor -->
<!-- draft-state: ready -->
# Upstream issue draft: koala73/worldmonitor

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/koala73/worldmonitor/issues/new
- **Stars:** 91359 · **Generated:** 2026-11-30T18:42:55.068Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Test" workflow failing on main since 2026-11-30
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Test** workflow (`.github/workflows/test.yml`) on `main` has been failing since 2026-11-30. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/koala73/worldmonitor/actions/runs/46481560942 — dark (conclusion: `failure`), 2026-11-30 18:11 UTC
- Dark since: 2026-11-30 18:11 UTC (first run of the current streak)
- Job / step: `unit-shard (5)` → `Data tests without built output`
- Likely cause: Error: drainPromiseHandlers: the raced timeout must not dedupe against the honored one never became true

<details><summary>End of the job log</summary>

```
test at tests/analytics-beacon-rejection.test.mts:1:67112
✖ keeps a raced timeout from deduping against an honored-abort timeout in one window (1.597598ms)
  Error: drainPromiseHandlers: the raced timeout must not dedupe against the honored one never became true
      at drainPromiseHandlers (/home/runner/work/worldmonitor/worldmonitor/tests/analytics-beacon-rejection.test.mts:201:20)
      at async TestContext.<anonymous> (/home/runner/work/worldmonitor/worldmonitor/tests/analytics-beacon-rejection.test.mts:2399:7)
      at async Test.run (node:internal/test_runner/test:1409:7)
      at async Suite.processPendingSubtests (node:internal/test_runner/test:974:7)
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining worldmonitor!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
