<!-- dark-draft: Fei-Craft/DS-Bot -->
<!-- draft-state: ready -->
# Upstream issue draft: Fei-Craft/DS-Bot

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/Fei-Craft/DS-Bot/issues/new
- **Stars:** 9295 · **Generated:** 2026-11-29T18:37:46.113Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Test" workflow failing on main since 2026-11-28
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Test** workflow (`.github/workflows/test.yml`) on `main` has been failing since 2026-11-28. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/Fei-Craft/DS-Bot/actions/runs/46179320404 — dark (conclusion: `failure`), 2026-11-28 19:05 UTC
- Dark since: 2026-11-28 19:05 UTC (first run of the current streak)
- Job / step: `ubuntu-latest · Node 22` → `Run npm test`
- Likely cause: # fail 0

<details><summary>End of the job log</summary>

```
# suites 33
# pass 5939
# fail 0
# cancelled 21
# skipped 5
# todo 0
# duration_ms 234852.905656
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining DS-Bot!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
