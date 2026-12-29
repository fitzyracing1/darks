<!-- dark-draft: koala73/worldmonitor -->
<!-- draft-state: ready -->
# Upstream issue draft: koala73/worldmonitor

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/koala73/worldmonitor/issues/new
- **Stars:** 96446 · **Generated:** 2026-12-29T18:39:01.569Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Railway Native Deploy Health" workflow failing on main since 2026-12-29
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Railway Native Deploy Health** workflow (`.github/workflows/railway-deploy-drift.yml`) on `main` has been failing since 2026-12-29. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/koala73/worldmonitor/actions/runs/52584511008 — dark (conclusion: `failure`), 2026-12-29 18:20 UTC
- Dark since: 2026-12-29 12:21 UTC (first run of the current streak)
- Job / step: `Railway native deployment health` → `Check Railway deployment configuration and drift`
- Likely cause: Deepened 5 service history read(s) the 50-record window could not settle (deep window 400): 0 reclassified, 0 failed, 5 unchanged.

<details><summary>End of the job log</summary>

```
Railway deploy-drift check: head=4547bc467 source=--head vs-origin-main=exact grace=fa53b35ee services=96 {"CURRENT":31,"CURRENT_FOR_CLOSURE":60,"NO_BUILD_IN_WINDOW":5}
Railway deploy-drift check found 5 service(s) with deployment or source-verification problems:
- seed-consumer-aggregate [NO_BUILD_IN_WINDOW] no deployment in the window ever reached a running state
- seed-consumer-prices [NO_BUILD_IN_WINDOW] no deployment in the window ever reached a running state
- seed-consumer-prices-publish [NO_BUILD_IN_WINDOW] no deployment in the window ever reached a running state
- umami [NO_BUILD_IN_WINDOW] no deployment in the window ever reached a running state
- umami-retention [NO_BUILD_IN_WINDOW] no deployment in the window ever reached a running state
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining worldmonitor!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
