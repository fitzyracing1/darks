<!-- dark-draft: Fei-Craft/DS-Bot -->
<!-- draft-state: ready -->
# Upstream issue draft: Fei-Craft/DS-Bot

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/Fei-Craft/DS-Bot/issues/new
- **Stars:** 9666 · **Generated:** 2026-12-03T01:11:12.118Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Test" workflow failing on main since 2026-12-01
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Test** workflow (`.github/workflows/test.yml`) on `main` has been failing since 2026-12-01. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/Fei-Craft/DS-Bot/actions/runs/46947794881 — dark (conclusion: `failure`), 2026-12-02 19:08 UTC
- Dark since: 2026-12-01 19:07 UTC (first run of the current streak)
- Job / step: `windows-latest · Node 24 (shard 4/4)` → `Run unit tests (Windows shard 4/4)`
- Likely cause: expected: 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\dsb-ws-multi-idQCp6\\proj-a',

<details><summary>End of the job log</summary>

```
    generatedMessage: true,
    code: 'ERR_ASSERTION',
    actual: 'C:\\Users\\runneradmin\\AppData\\Local\\Temp\\dsb-ws-multi-idQCp6\\proj-a',
    expected: 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\dsb-ws-multi-idQCp6\\proj-a',
    operator: 'strictEqual',
    diff: 'simple'
  }
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining DS-Bot!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
