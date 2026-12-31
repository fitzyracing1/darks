<!-- dark-draft: DeadInternetStudios/100x-engineer-skill -->
<!-- draft-state: ready -->
# Upstream issue draft: DeadInternetStudios/100x-engineer-skill

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/DeadInternetStudios/100x-engineer-skill/issues/new
- **Stars:** 12555 · **Generated:** 2026-12-31T00:48:19.808Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "audit-status" workflow failing on main since 2026-12-30
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **audit-status** workflow (`.github/workflows/audit-status.yml`) on `main` has been failing since 2026-12-30. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/DeadInternetStudios/100x-engineer-skill/actions/runs/52722312956 — dark (conclusion: `failure`), 2026-12-30 09:34 UTC
- Dark since: 2026-12-30 09:34 UTC (first run of the current streak)
- Job / step: `audit` → `Scorecard result published for main`
- Likely cause: Vulnerabilities scores 7, below the floor 10.

<details><summary>End of the job log</summary>

```
notice: 100x-wrapup is pending: the skill changed after this audit ran. Audits: Gen Agent Trust Hub (pass when it ran), Socket Security (pass when it ran).
##[warning]NOT VERIFIED: 2 of 2 required audits wait for skills.sh to scan the skill again, so nothing says it passes as it is today. skills.sh scans again by itself and the audit-status workflow reads the result each d…
sponsors.json: GitHub says 1, plus 3 is 4. Read from https://img.shields.io/github/sponsors/DeadInternetStudios.json.
NOT PUSHED: the badge files did not change (d9b077ccc1) on badges.
FAIL: 2 Scorecard floors missed in the remote result.
problem: SAST scores 9, below the floor 10.
problem: Vulnerabilities scores 7, below the floor 10.
##[error]SAST scores 9, below the floor 10.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining 100x-engineer-skill!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
