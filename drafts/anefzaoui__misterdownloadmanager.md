<!-- dark-draft: anefzaoui/misterdownloadmanager -->
<!-- draft-state: ready -->
# Upstream issue draft: anefzaoui/misterdownloadmanager

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anefzaoui/misterdownloadmanager/issues/new
- **Stars:** 24268 · **Generated:** 2026-12-14T12:47:07.984Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Website" workflow failing on main since 2026-12-14
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Website** workflow (`.github/workflows/pages.yml`) on `main` has been failing since 2026-12-14. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/anefzaoui/misterdownloadmanager/actions/runs/49285629269 — dark (conclusion: `failure`), 2026-12-14 12:24 UTC
- Dark since: 2026-12-14 12:24 UTC (first run of the current streak)
- Job / step: `build` → `Build the site`
- Likely cause: error: the built site fails the search-engine checks above (tools/website/seo_check.py)

<details><summary>End of the job log</summary>

```
  uk: 180 pages, 2401 text(s) not translated yet
  nl: 180 pages, 2400 text(s) not translated yet
  th: 180 pages, 2401 text(s) not translated yet
  bn: 180 pages, 2400 text(s) not translated yet
181 pages in 22 language(s) -> /home/runner/work/misterdownloadmanager/misterdownloadmanager/target/site
seo_check: 3962 pages, 27 checks, 1 failed: internal links: the page exists
error: the built site fails the search-engine checks above (tools/website/seo_check.py)
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining misterdownloadmanager!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
