<!-- dark-draft: anomalyco/opencode -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/opencode

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/opencode/issues/new
- **Stars:** 231696 · **Generated:** 2026-12-08T06:46:47.360Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "check-test" workflow failing on dev since 2026-12-07
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **check-test** workflow (`.github/workflows/check-test.yml`) on `dev` has been failing since 2026-12-07. Here is what I saw, in case it's useful:

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/48002504027 — dark (conclusion: `failure`), 2026-12-08 06:28 UTC
- Dark since: 2026-12-07 17:08 UTC (first run of the current streak)
- Job / step: `unit (windows)` → `Run unit tests`
- Likely cause: @opencode/core#test: command (C:\runner\_work\opencode\opencode\packages\core) C:\Users\runneradmin\.bun\bin\bun.exe run test exited (1)

<details><summary>End of the job log</summary>

```
[06:30:47.922] INFO (#50155): watcher subscribe {
  path: "C:\\Users\\runneradmin\\AppData\\Local\\Temp\\oc-s0-x7513i\\tmp\\opencode-core-test-1MAex2\\config\\AGENTS.md",
  type: "file",
  ignores: 0,
}
[06:30:47.923] INFO (#50155): watcher subscribe {
  path: "C:\\Users\\runneradmin\\AppData\\Local\\Temp\\oc-s0-x7513i\\.claude\\CLAUDE.md",
##[error]@opencode/core#test: command (C:\runner\_work\opencode\opencode\packages\core) C:\Users\runneradmin\.bun\bin\bun.exe run test exited (1)
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining opencode!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
