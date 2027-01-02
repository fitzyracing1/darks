<!-- dark-draft: future-agi/omega -->
<!-- draft-state: ready -->
# Upstream issue draft: future-agi/omega

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/future-agi/omega/issues/new
- **Stars:** 8651 · **Generated:** 2027-01-02T06:40:42.435Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("Omega OSS CI", "Journeys", "Security scanning")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Omega OSS CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/future-agi/omega/actions/runs/53154040407 — dark (conclusion: `failure`), 2027-01-01 14:47 UTC
- Dark since: 2026-12-25 17:39 UTC (first run of the current streak)
- Likely cause: no cause found in annotations

### Journeys (`.github/workflows/journeys.yml`)

- Latest run on `main`: https://github.com/future-agi/omega/actions/runs/53247601661 — dark (conclusion: `failure`), 2027-01-02 04:22 UTC
- Dark since: 2026-12-29 04:20 UTC (first run of the current streak)
- Job / step: `walk (core)` → `Run the walk`
- Likely cause: walk: FAILED: full-screen chat, trust accepted

<details><summary>End of the job log</summary>

```
   ok: the reply shows the tool call
   ok: the tool's result: one line read
   ok: the final answer
   ok: the session is saved
== 4. The full-screen chat under a pty: the trust card, accepted
pty walk (accept): the screen did not show "and before most"; transcript in /home/runner/work/_temp/journey-core/core-walk.4tY9sd/chat-tui-accept.txt
walk: FAILED: full-screen chat, trust accepted
##[error]Process completed with exit code 1.
```

</details>

### Security scanning (`.github/workflows/security.yml`)

- Latest run on `main`: https://github.com/future-agi/omega/actions/runs/53154040264 — dark (conclusion: `cancelled`), 2027-01-01 14:47 UTC
- Dark since: 2027-01-01 08:16 UTC (first run of the current streak)
- Job / step: `codeql-part (javascript-10)` → `Analyze`
- Likely cause: The job has exceeded the maximum execution time of 1h30m0s

<details><summary>End of the job log</summary>

```
Finished interpreting file coverage baseline information.
Interpreting diagnostic messages...
Found 1 raw diagnostic messages.
Processed diagnostic messages (removed 0 due to limits, created 0 summary diagnostics for status page).
Interpreted diagnostic messages (34ms).
Exporting results to SARIF...
Computing up to 20012 paths for query js/shell-command-injection-from-environment. This may take a while.
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining omega!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
