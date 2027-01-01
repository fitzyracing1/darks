<!-- dark-draft: rocketride-org/rocketride-server -->
<!-- draft-state: ready -->
# Upstream issue draft: rocketride-org/rocketride-server

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/rocketride-org/rocketride-server/issues/new
- **Stars:** 19763 · **Generated:** 2027-01-01T12:38:51.375Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "OS Matrix — compile + test" workflow failing on develop since 2027-01-01
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **OS Matrix — compile + test** workflow (`.github/workflows/os-matrix.yml`) on `develop` has been failing since 2027-01-01. Here is what I saw, in case it's useful:

- Latest run on `develop`: https://github.com/rocketride-org/rocketride-server/actions/runs/53098869934 — dark (conclusion: `failure`), 2027-01-01 06:11 UTC
- Dark since: 2027-01-01 06:11 UTC (first run of the current streak)
- Job / step: `almalinux:10` → `Unit tests`
- Likely cause: Message: Python error 1

<details><summary>End of the job log</summary>

```
= 5 failed, 16978 passed, 473 skipped, 8 warnings, 10 errors in 441.63s (0:07:21) =
[126MB] Exit: Python (ap:0x3c) init.cpp:1,001
        Message: Python error 1
    at ChildProcess.<anonymous> (/__w/rocketride-server/rocketride-server/scripts/lib/exec.js:266:12)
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
