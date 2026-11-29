<!-- dark-draft: rddmwmddr/android-ad-cleaner -->
<!-- draft-state: ready -->
# Upstream issue draft: rddmwmddr/android-ad-cleaner

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/rddmwmddr/android-ad-cleaner/issues/new
- **Stars:** 9127 · **Generated:** 2026-11-29T18:37:46.113Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "triage-audit" workflow failing on main since 2026-11-14
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **triage-audit** workflow (`.github/workflows/triage-audit.yml`) on `main` has been failing since 2026-11-14. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/rddmwmddr/android-ad-cleaner/actions/runs/46195111763 — dark (conclusion: `failure`), 2026-11-28 22:08 UTC
- Dark since: 2026-11-14 02:02 UTC (first run of the current streak)
- Job / step: `triage-audit` → `审计标签集`
- Likely cause: #1558  doc.triage.one-category-label  新机型

<details><summary>End of the job log</summary>

```
#1466  doc.triage.one-category-label  blocked-on-device,waiting-for-verify
#1467  doc.triage.one-category-label  ready-for-agent
#1468  doc.triage.one-category-label  ready-for-agent
#1469  doc.triage.one-category-label  needs-triage
#1554  doc.triage.one-category-label  新机型
#1557  doc.triage.one-category-label  (无标签)
#1558  doc.triage.one-category-label  新机型
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining android-ad-cleaner!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
