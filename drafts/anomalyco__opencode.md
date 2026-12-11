<!-- dark-draft: anomalyco/opencode -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/opencode

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/opencode/issues/new
- **Stars:** 232372 · **Generated:** 2026-12-11T06:53:18.257Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "check-test" workflow failing on dev since 2026-12-10
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **check-test** workflow (`.github/workflows/check-test.yml`) on `dev` has been failing since 2026-12-10. Here is what I saw, in case it's useful:

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/48729283519 — dark (conclusion: `failure`), 2026-12-11 06:33 UTC
- Dark since: 2026-12-10 12:08 UTC (first run of the current streak)
- Job / step: `unit (windows)` → `Run unit tests`
- Likely cause: @opencode/ai#test: command (C:\runner\_work\opencode\opencode\packages\ai) C:\Users\runneradmin\.bun\bin\bun.exe run test exited (1)

<details><summary>End of the job log</summary>

```
(pass) the list and its keys are Chrome's > a question searches [0.87ms]
(pass) the list and its keys are Chrome's > the start of a host completes to the site [0.73ms]
(pass) the list and its keys are Chrome's > the start of a path completes to the page [1.41ms]
(pass) the list and its keys are Chrome's > a whole address of the history is its page [2.20ms]
(pass) the list and its keys are Chrome's > an address that is not in the history opens as typed [0.40ms]
(pass) the list and its keys are Chrome's > a host with a port opens as typed [0.45ms]
(pass) the list and its keys are Chrome's > Backspace removes the completed part and the typed text is first [0.58ms]
##[error]@opencode/ai#test: command (C:\runner\_work\opencode\opencode\packages\ai) C:\Users\runneradmin\.bun\bin\bun.exe run test exited (1)
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining opencode!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
