<!-- dark-draft: rddmwmddr/android-ad-cleaner -->
<!-- draft-state: ready -->
# Upstream issue draft: rddmwmddr/android-ad-cleaner

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/rddmwmddr/android-ad-cleaner/issues/new
- **Stars:** 9974 · **Generated:** 2026-12-26T18:33:59.039Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "triage-audit" workflow failing on main since 2026-12-02
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **triage-audit** workflow (`.github/workflows/triage-audit.yml`) on `main` has been failing since 2026-12-02. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/rddmwmddr/android-ad-cleaner/actions/runs/51855149070 — dark (conclusion: `failure`), 2026-12-25 22:07 UTC
- Dark since: 2026-12-02 22:12 UTC (first run of the current streak)
- Job / step: `triage-audit` → `审计标签集`
- Likely cause: #1616  doc.triage.one-category-label  (无标签)

<details><summary>End of the job log</summary>

```
#1601  doc.triage.one-category-label  新机型
#1602  doc.triage.one-category-label  (无标签)
#1603  doc.triage.one-category-label  (无标签)
#1604  doc.triage.one-category-label  in-progress
#1613  doc.triage.one-category-label  (无标签)
#1614  doc.triage.one-category-label  新机型
#1616  doc.triage.one-category-label  (无标签)
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining android-ad-cleaner!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
