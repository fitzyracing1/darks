<!-- dark-draft: rddmwmddr/android-ad-cleaner -->
<!-- draft-state: ready -->
# Upstream issue draft: rddmwmddr/android-ad-cleaner

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/rddmwmddr/android-ad-cleaner/issues/new
- **Stars:** 10030 · **Generated:** 2026-12-30T06:43:41.127Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("triage-audit", "dependency-audit")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### triage-audit (`.github/workflows/triage-audit.yml`)

- Latest run on `main`: https://github.com/rddmwmddr/android-ad-cleaner/actions/runs/52624111907 — dark (conclusion: `failure`), 2026-12-29 22:07 UTC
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

### dependency-audit (`.github/workflows/dependency-audit.yml`)

- Latest run on `main`: https://github.com/rddmwmddr/android-ad-cleaner/actions/runs/52200324148 — dark (conclusion: `failure`), 2026-12-28 01:11 UTC
- Dark since: 2026-12-28 01:11 UTC (first run of the current streak)
- Job / step: `pip-audit` → `扫描 requirements.txt`
- Likely cause: pillow 13.0.0  CVE-2026-137940

<details><summary>End of the job log</summary>

```
Downloading pyparsing-3.3.4-py3-none-any.whl (124 kB)
Installing collected packages: sortedcontainers, boolean.py, urllib3, tomli-w, tomli, pyparsing, pygments, platformdirs, pip-api, packaging, packageurl-python, msgpack, mdurl, license-expression, idna, filelock, defused…
Successfully installed CacheControl-0.15.0 boolean.py-5.0 certifi-2026.11.20 charset_normalizer-3.5.3 cyclonedx-python-lib-11.14.0 defusedxml-0.7.1 filelock-4.7.0 idna-3.22 license-expression-30.4.4 markdown-it-py-4.4.0…
Found 1 known vulnerability in 1 package
Name   Version ID              Fix Versions
------ ------- --------------- ------------
pillow 13.0.0  CVE-2026-137940
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining android-ad-cleaner!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
