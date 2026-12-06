<!-- dark-draft: activepieces/activepieces -->
<!-- draft-state: ready -->
# Upstream issue draft: activepieces/activepieces

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/activepieces/activepieces/issues/new
- **Stars:** 25915 · **Generated:** 2026-12-06T12:40:03.728Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "DAST (ZAP) — Staging" workflow failing on main since 2026-12-01
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **DAST (ZAP) — Staging** workflow (`.github/workflows/dast.yml`) on `main` has been failing since 2026-12-01. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/activepieces/activepieces/actions/runs/47601652889 — dark (conclusion: `failure`), 2026-12-06 03:07 UTC
- Dark since: 2026-12-01 03:11 UTC (first run of the current streak)
- Job / step: `zap-dast` → `Acquire staging JWT`
- Likely cause: Sign-in to staging failed (no token returned).

<details><summary>End of the job log</summary>

```
Updating files:  98% (37502/38267)
Updating files:  99% (37885/38267)
Updating files: 100% (38267/38267)
Updating files: 100% (38267/38267), done.
Switched to a new branch 'main'
branch 'main' set up to track 'origin/main'.
81d83c7d7fa7967c34b6a05aa0742073118b5b3e
##[error]Sign-in to staging failed (no token returned).
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining activepieces!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
