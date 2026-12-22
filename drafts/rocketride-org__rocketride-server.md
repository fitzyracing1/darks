<!-- dark-draft: rocketride-org/rocketride-server -->
<!-- draft-state: ready -->
# Upstream issue draft: rocketride-org/rocketride-server

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/rocketride-org/rocketride-server/issues/new
- **Stars:** 19822 · **Generated:** 2026-12-22T00:48:04.744Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow failing on develop since 2026-12-21
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `develop` has been failing since 2026-12-21. Here is what I saw, in case it's useful:

- Latest run on `develop`: https://github.com/rocketride-org/rocketride-server/actions/runs/50843095382 — dark (conclusion: `failure`), 2026-12-21 16:12 UTC
- Dark since: 2026-12-21 16:11 UTC (first run of the current streak)
- Job / step: `Build / Windows Server 2022` → `Run the test suites`
- Likely cause: Message: Python error 1

<details><summary>End of the job log</summary>

```
= 1 failed, 17391 passed, 299 skipped, 363 deselected, 43 warnings in 1328.26s (0:22:08) =
[648MB] Exit: Python (ap:0x3c) init.cpp:690
        Message: Python error 1
    at ChildProcess.<anonymous> (D:\a\rocketride-server\rocketride-server\scripts\lib\exec.js:266:12)
    at ChildProcess.emit (node:events:519:28)
    at maybeClose (node:internal/child_process:1101:16)
    at ChildProcess._handle.onexit (node:internal/child_process:304:5)
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rocketride-server!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
