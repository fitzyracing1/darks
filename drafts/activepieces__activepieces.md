<!-- dark-draft: activepieces/activepieces -->
<!-- draft-state: ready -->
# Upstream issue draft: activepieces/activepieces

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/activepieces/activepieces/issues/new
- **Stars:** 26201 · **Generated:** 2026-12-20T00:49:26.794Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "DAST (ZAP) — Staging" workflow failing on main since 2026-12-01
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **DAST (ZAP) — Staging** workflow (`.github/workflows/dast.yml`) on `main` has been failing since 2026-12-01. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/activepieces/activepieces/actions/runs/50435604557 — dark (conclusion: `failure`), 2026-12-19 03:06 UTC
- Dark since: 2026-12-01 03:11 UTC (first run of the current streak)
- Job / step: `zap-dast` → `Acquire staging JWT`
- Likely cause: Sign-in to staging failed (no token returned).

<details><summary>End of the job log</summary>

```
Updating files:  98% (38272/39053)
Updating files:  99% (38663/39053)
Updating files: 100% (39053/39053)
Updating files: 100% (39053/39053), done.
Switched to a new branch 'main'
branch 'main' set up to track 'origin/main'.
d37c0ab4f0e3c0eb1ccfe1fd2b0a8ad6229ef297
##[error]Sign-in to staging failed (no token returned).
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining activepieces!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
