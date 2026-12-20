<!-- dark-draft: koala73/worldmonitor -->
<!-- draft-state: ready -->
# Upstream issue draft: koala73/worldmonitor

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/koala73/worldmonitor/issues/new
- **Stars:** 95781 · **Generated:** 2026-12-20T06:40:22.542Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Railway Native Deploy Health" workflow failing on main since 2026-12-20
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Railway Native Deploy Health** workflow (`.github/workflows/railway-deploy-drift.yml`) on `main` has been failing since 2026-12-20. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/koala73/worldmonitor/actions/runs/50590750621 — dark (conclusion: `failure`), 2026-12-20 06:22 UTC
- Dark since: 2026-12-20 06:22 UTC (first run of the current streak)
- Job / step: `Railway native deployment health` → `Check Railway deployment configuration and drift`
- Likely cause: Deepened 2 service history read(s) the 50-record window could not settle (deep window 400): 0 reclassified, 0 failed, 2 unchanged.

<details><summary>End of the job log</summary>

```
Railway operational-config audit passed: live Railway configuration matches repository policy.
Read 96 service histories in 1 fleet page(s) (500 records), 0 direct fallback(s).
Deepened 2 service history read(s) the 50-record window could not settle (deep window 400): 0 reclassified, 0 failed, 2 unchanged.
Railway deploy-drift check: head=acff41862 source=--head vs-origin-main=exact grace=0dd93677a services=96 {"PENDING_BUILD":8,"CURRENT_FOR_CLOSURE":58,"CURRENT":28,"BEHIND":2}
Railway deploy-drift check found 2 service(s) with deployment or source-verification problems:
- seed-electricity-prices [BEHIND] running 8e8111a38 from 2026-12-20T05:28:23.709Z, which predates 0dd93677a and is missing 14 path(s) that reach it — no build and no rejection recorded
- seed-fx-rates [BEHIND] running 8e8111a38 from 2026-12-20T05:28:23.594Z, which predates 0dd93677a and is missing 14 path(s) that reach it — no build and no rejection recorded
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining worldmonitor!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
