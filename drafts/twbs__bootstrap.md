<!-- dark-draft: twbs/bootstrap -->
<!-- draft-state: ready -->
# Upstream issue draft: twbs/bootstrap

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/twbs/bootstrap/issues/new
- **Stars:** 175715 · **Generated:** 2027-01-02T12:36:41.080Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Linkinator" workflow failing on main since 2027-01-01
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Linkinator** workflow (`.github/workflows/linkinator.yml`) on `main` has been failing since 2027-01-01. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/twbs/bootstrap/actions/runs/53086714606 — dark (conclusion: `failure`), 2027-01-01 04:11 UTC
- Dark since: 2027-01-01 04:11 UTC (first run of the current streak)
- Job / step: `linkinator` → `Run linkinator`
- Likely cause: Detected 4 broken links.

<details><summary>End of the job log</summary>

```
  Indexed 1 language
  Indexed 142 pages
  Indexed 11836 words
  Indexed 0 filters
  Indexed 0 sorts
Finished in 0.519 seconds
Scanning _site
##[error][] https://www.quirksmode.org/blog/archives/2014/02/mouse_event_bub.html - Connect Timeout Error (attempted addresses: 85.10.159.35:443, 2a01:7c8:f0:1031:0:2:ac8d:2e44:443, timeout: 10000ms)
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining bootstrap!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
