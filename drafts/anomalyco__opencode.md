<!-- dark-draft: anomalyco/opencode -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/opencode

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/opencode/issues/new
- **Stars:** 232428 · **Generated:** 2026-12-11T12:47:31.333Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on dev ("check-test", "nightly-beta")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### check-test (`.github/workflows/check-test.yml`)

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/48780470717 — dark (conclusion: `failure`), 2026-12-11 12:14 UTC
- Dark since: 2026-12-10 12:08 UTC (first run of the current streak)
- Job / step: `unit (windows)` → `Run unit tests`
- Likely cause: @opencode/ai#test: command (C:\runner\_work\opencode\opencode\packages\ai) C:\Users\runneradmin\.bun\bin\bun.exe run test exited (1)

<details><summary>End of the job log</summary>

```
(pass) a page, frame or service worker of the profile cannot set or clear the app's badge [487.49ms]
src\browser\electron-crash.test.ts:
(pass) a page whose process ends is logged once with Electron's reason and exit code and its origin only, and the agent hears the reason [5160.12ms]
src\browser\electron-dialogs.test.ts:
(pass) the pinned Electron hands the pane every dialog of a sandboxed page, which never hangs or shows a native box [3705.38ms]
src\browser\electron-history.test.ts:
(pass) a history store that cannot open never weakens a sign-out or an import, and a damaged one is cleared by deleting it [2034.39ms]
##[error]@opencode/ai#test: command (C:\runner\_work\opencode\opencode\packages\ai) C:\Users\runneradmin\.bun\bin\bun.exe run test exited (1)
```

</details>

### nightly-beta (`.github/workflows/nightly-beta.yml`)

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/48754111823 — dark (conclusion: `failure`), 2026-12-11 09:26 UTC
- Dark since: 2026-12-11 09:26 UTC (first run of the current streak)
- Job / step: `dispatch` → `Dispatch beta test runs`
- Likely cause: could not create workflow dispatch event: HTTP 422: No ref found for: beta (https://api.github.com/repos/anomalyco/opencode/actions/workflows/396447938/dispatches)

<details><summary>End of the job log</summary>

```
Metadata: read
Secret source: Actions
Cache mode: write
Prepare workflow directory
Prepare all required actions
Complete job name: dispatch
could not create workflow dispatch event: HTTP 422: No ref found for: beta (https://api.github.com/repos/anomalyco/opencode/actions/workflows/396447938/dispatches)
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining opencode!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
