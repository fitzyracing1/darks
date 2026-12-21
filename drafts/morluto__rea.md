<!-- dark-draft: morluto/rea -->
<!-- draft-state: ready -->
# Upstream issue draft: morluto/rea

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/morluto/rea/issues/new
- **Stars:** 505667 · **Generated:** 2026-12-21T00:57:22.137Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Release" workflow failing on main since 2026-12-20
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Release** workflow (`.github/workflows/release.yml`) on `main` has been failing since 2026-12-20. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/morluto/rea/actions/runs/50700853630 — dark (conclusion: `failure`), 2026-12-21 00:26 UTC
- Dark since: 2026-12-20 12:28 UTC (first run of the current streak)
- Job / step: `Update release proposal` → `Respect finalized release notes`
- Likely cause: gh: API rate limit already exceeded for site ID installation.

<details><summary>End of the job log</summary>

```
Prepare workflow directory
Prepare all required actions
Getting action download info
Download action repository 'actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1' (SHA:3d3c42e5aac5ba805825da76410c181273ba90b1)
Download action repository 'actions/setup-node@8fccf151e3ba8038c300f83b40c8fd1e94f9c5ce' (SHA:8fccf151e3ba8038c300f83b40c8fd1e94f9c5ce)
Complete job name: Update release proposal
gh: API rate limit already exceeded for site ID installation.
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rea!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
