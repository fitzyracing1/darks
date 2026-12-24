<!-- dark-draft: rocketride-org/rocketride-server -->
<!-- draft-state: ready -->
# Upstream issue draft: rocketride-org/rocketride-server

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/rocketride-org/rocketride-server/issues/new
- **Stars:** 19804 · **Generated:** 2026-12-24T06:43:42.451Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow failing on develop since 2026-12-24
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `develop` has been failing since 2026-12-24. Here is what I saw, in case it's useful:

- Latest run on `develop`: https://github.com/rocketride-org/rocketride-server/actions/runs/51498469484 — dark (conclusion: `failure`), 2026-12-24 03:13 UTC
- Dark since: 2026-12-24 03:13 UTC (first run of the current streak)
- Job / step: `Build / macOS (ARM64)` → `Run the test suites`
- Likely cause: Message: Python error 1

<details><summary>End of the job log</summary>

```
= 1 failed, 21245 passed, 329 skipped, 364 deselected, 57 warnings in 3272.86s (0:54:32) =
[1,581MB] Exit: Python (ap:0x3c) init.cpp:984
          Message: Python error 1
    at ChildProcess.<anonymous> (/Users/runner/work/rocketride-server/rocketride-server/scripts/lib/exec.js:266:12)
    at ChildProcess.emit (node:events:514:28)
    at maybeClose (node:internal/child_process:1172:16)
    at ChildProcess._handle.onexit (node:internal/child_process:335:5)
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rocketride-server!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
