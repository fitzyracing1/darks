<!-- dark-draft: mvanhorn/last30days-skill -->
<!-- draft-state: ready -->
# Upstream issue draft: mvanhorn/last30days-skill

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/mvanhorn/last30days-skill/issues/new
- **Stars:** 88750 · **Generated:** 2026-12-30T00:49:43.865Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** latest run was skipped, not failed — probably not worth filing

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("Reddit canary", "Tag release")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Reddit canary (`.github/workflows/reddit-canary.yml`)

- Latest run on `main`: https://github.com/mvanhorn/last30days-skill/actions/runs/52530345155 — dark (conclusion: `failure`), 2026-12-29 13:25 UTC
- Dark since: 2026-12-20 13:29 UTC (first run of the current streak)
- Job / step: `Reddit canary` → `Run canary`
- Likely cause: FAIL

<details><summary>End of the job log</summary>

```
| brave: Steam Deck | challenged | 429 | 0 | 0 results, 0 reddit threads |
| ddg: Steam Deck | challenged | 202 | 0 | 0 results, 0 reddit threads |
| startpage: Steam Deck | challenged | 200 | 0 | 0 results, 0 reddit threads |
| arctic: known ids | down | 301 | 0 | HTTP 301 |
FAIL
- arctic: known ids: Arctic hydration is down (HTTP 301)
- no discovery rung served since 2026-11-16T07:39+00:00 (challenged two days running)
##[error]Process completed with exit code 1.
```

</details>

### Tag release (`.github/workflows/tag-release.yml`)

- Latest run on `main`: https://github.com/mvanhorn/last30days-skill/actions/runs/52541558838 — dark (conclusion: `skipped`), 2026-12-29 14:29 UTC
- Dark since: 2026-12-29 12:10 UTC (first run of the current streak)
- Likely cause: run skipped

If this is already known or expected, feel free to close. Thanks for maintaining last30days-skill!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
