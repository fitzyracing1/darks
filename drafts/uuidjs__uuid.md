<!-- dark-draft: uuidjs/uuid -->
<!-- draft-state: ready -->
# Upstream issue draft: uuidjs/uuid

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/uuidjs/uuid/issues/new
- **Stars:** 15352 · **Generated:** 2026-12-11T06:53:18.257Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Browser" workflow failing on main since 2026-12-08
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Browser** workflow (`.github/workflows/browser.yml`) on `main` has been failing since 2026-12-08. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/uuidjs/uuid/actions/runs/48144734802 — dark (conclusion: `failure`), 2026-12-08 19:40 UTC
- Dark since: 2026-12-08 19:40 UTC (first run of the current streak)
- Job / step: `browser` → `Test Browser`
- Likely cause: Spec Files:	 0 passed, 4 failed, 4 total (100% completed) in 00:00:06

<details><summary>End of the job log</summary>

```
[2-0]   syscall: 'write'
[2-0] }
[2-0]
[2-0] Node.js v20.20.2
[2-0] FAILED (1 retries)
Spec Files:	 0 passed, 4 failed, 4 total (100% completed) in 00:00:06
Visit https://automation.browserstack.com/builds/r1gdlitnupzzsim6otfdvvv46xctdarjspzk0yhw to view build report, insights, and many more debugging information all at one place!
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining uuid!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
