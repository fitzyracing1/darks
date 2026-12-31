<!-- dark-draft: future-agi/omega -->
<!-- draft-state: ready -->
# Upstream issue draft: future-agi/omega

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/future-agi/omega/issues/new
- **Stars:** 8345 · **Generated:** 2026-12-31T12:37:59.785Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("Omega OSS CI", "Journeys")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Omega OSS CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/future-agi/omega/actions/runs/52920990690 — dark (conclusion: `failure`), 2026-12-31 07:07 UTC
- Dark since: 2026-12-25 17:39 UTC (first run of the current streak)
- Likely cause: no cause found in annotations

### Journeys (`.github/workflows/journeys.yml`)

- Latest run on `main`: https://github.com/future-agi/omega/actions/runs/52920990489 — dark (conclusion: `failure`), 2026-12-31 07:07 UTC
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
pty walk (accept): the screen did not show "and before most"; transcript in /home/runner/work/_temp/journey-core/core-walk.grbWG0/chat-tui-accept.txt
walk: FAILED: full-screen chat, trust accepted
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining omega!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
