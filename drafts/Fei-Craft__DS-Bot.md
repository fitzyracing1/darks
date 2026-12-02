<!-- dark-draft: Fei-Craft/DS-Bot -->
<!-- draft-state: ready -->
# Upstream issue draft: Fei-Craft/DS-Bot

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/Fei-Craft/DS-Bot/issues/new
- **Stars:** 9595 · **Generated:** 2026-12-02T06:59:43.589Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Test" workflow failing on main since 2026-12-01
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Test** workflow (`.github/workflows/test.yml`) on `main` has been failing since 2026-12-01. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/Fei-Craft/DS-Bot/actions/runs/46722775880 — dark (conclusion: `failure`), 2026-12-01 19:07 UTC
- Dark since: 2026-12-01 19:07 UTC (first run of the current streak)
- Job / step: `windows-latest · Node 24 (shard 4/4)` → `Run unit tests (Windows shard 4/4)`
- Likely cause: Error: until: the condition did not hold within 2 s

<details><summary>End of the job log</summary>

```
test at test\work-dir.test.js:335:1
✖ a group's permissions hold for every member there in place of its own, until the user clears them (4417.9969ms)
  Error: until: the condition did not hold within 2 s
      at until (file:///D:/a/DS-Bot/DS-Bot/ds-bot/test/work-dir.test.js:159:33)
      at async TestContext.<anonymous> (file:///D:/a/DS-Bot/DS-Bot/ds-bot/test/work-dir.test.js:374:3)
      at async Test.run (node:internal/test_runner/test:1409:7)
      at async Test.processPendingSubtests (node:internal/test_runner/test:974:7)
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining DS-Bot!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
