<!-- dark-draft: mvanhorn/last30days-skill -->
<!-- draft-state: ready -->
# Upstream issue draft: mvanhorn/last30days-skill

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/mvanhorn/last30days-skill/issues/new
- **Stars:** 86579 · **Generated:** 2026-12-22T06:43:13.671Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Reddit canary" workflow failing on main since 2026-12-20
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Reddit canary** workflow (`.github/workflows/reddit-canary.yml`) on `main` has been failing since 2026-12-20. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/mvanhorn/last30days-skill/actions/runs/50810854723 — dark (conclusion: `failure`), 2026-12-21 13:26 UTC
- Dark since: 2026-12-20 13:29 UTC (first run of the current streak)
- Job / step: `Reddit canary` → `Run canary`
- Likely cause: FAIL

<details><summary>End of the job log</summary>

```
| startpage: Claude Code | challenged | 200 | 0 | 0 results, 0 reddit threads |
| brave: Steam Deck | challenged | 429 | 0 | 0 results, 0 reddit threads |
| ddg: Steam Deck | challenged | 202 | 0 | 0 results, 0 reddit threads |
| startpage: Steam Deck | challenged | 200 | 0 | 0 results, 0 reddit threads |
| arctic: known ids | ok | 200 | 4 | 4 of 4 known threads |
FAIL
- no discovery rung served since 2026-11-16T07:39+00:00 (challenged two days running)
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining last30days-skill!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
