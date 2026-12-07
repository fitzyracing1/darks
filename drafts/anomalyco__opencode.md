<!-- dark-draft: anomalyco/opencode -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/opencode

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/opencode/issues/new
- **Stars:** 231606 · **Generated:** 2026-12-07T18:41:48.851Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on dev ("nightly-beta", "Process daemon", "check-test")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### nightly-beta (`.github/workflows/nightly-beta.yml`)

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/47790000518 — dark (conclusion: `failure`), 2026-12-07 09:26 UTC
- Dark since: 2026-12-07 09:26 UTC (first run of the current streak)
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

### Process daemon (`.github/workflows/check-process-daemon.yml`)

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/47790975133 — dark (conclusion: `cancelled`), 2026-12-07 09:32 UTC
- Dark since: 2026-12-07 09:32 UTC (first run of the current streak)
- Job / step: `Windows (arm64)` → `Check Clippy`
- Likely cause: The job has exceeded the maximum execution time of 45m0s

<details><summary>End of the job log</summary>

```
    Checking downcast-rs v1.2.1
   Compiling serde_derive v1.0.229
    Checking portable-pty v0.9.0
    Checking crossbeam-channel v0.5.16
    Checking rand v0.9.5
    Checking fs2 v0.4.3
    Checking base64 v0.22.1
##[error]The operation was canceled.
```

</details>

### check-test (`.github/workflows/check-test.yml`)

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/47875164753 — dark (conclusion: `failure`), 2026-12-07 17:08 UTC
- Dark since: 2026-12-07 17:08 UTC (first run of the current streak)
- Job / step: `e2e (linux, app-2)` → `Run app e2e tests against production build`
- Likely cause: 1 failed

<details><summary>End of the job log</summary>

```
  1 failed
    [chromium] › e2e/regression/timeline-stream.spec.ts:1183:3 › background work › shows the shortcut for a blocking shell and lists background work in the capsule
  2 flaky
    [chromium] › e2e/regression/tabs.spec.ts:1903:1 › ⌘W past the side panel's last tab keeps the session tab
    [chromium] › e2e/regression/tabs.spec.ts:1916:1 › ⌘W past the side panel's last tab closes the session tab once ⌘W has rested
  403 passed (5.0m)
error: script "test:e2e:built" exited with code 1
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining opencode!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
