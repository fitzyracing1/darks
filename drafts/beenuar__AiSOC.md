<!-- dark-draft: beenuar/AiSOC -->
<!-- draft-state: ready -->
# Upstream issue draft: beenuar/AiSOC

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/beenuar/AiSOC/issues/new
- **Stars:** 9818 · **Generated:** 2026-12-09T00:54:53.033Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CodeQL alert gate" workflow failing on main since 2026-12-08
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CodeQL alert gate** workflow (`.github/workflows/codeql-alert-gate.yml`) on `main` has been failing since 2026-12-08. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/48189386595 — dark (conclusion: `failure`), 2026-12-08 23:43 UTC
- Dark since: 2026-12-08 23:43 UTC (first run of the current streak)
- Job / step: `Zero open CodeQL alerts` → `Gate — main`
- Likely cause: FAIL — 1 finding(s):

<details><summary>End of the job log</summary>

```
  analysed       go                       2026-12-08T23:47:31+00:00  (0d ago)
  analysed       javascript-typescript    2026-12-08T23:49:16+00:00  (0d ago)
  analysed       python                   2026-12-08T23:50:02+00:00  (0d ago)
open CodeQL alerts   1 (every severity, `note` included)
dismissed        62 — audited accepted risk, not gated here
FAIL — 1 finding(s):
  [open-alert] #1211 py/unused-global-variable [note] services/connectors/tests/connectors/test_connector_mitre_parity.py:39
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining AiSOC!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
