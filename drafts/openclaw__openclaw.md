<!-- dark-draft: openclaw/openclaw -->
<!-- draft-state: ready -->
# Upstream issue draft: openclaw/openclaw

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/openclaw/openclaw/issues/new
- **Stars:** 395982 · **Generated:** 2026-12-11T01:00:55.349Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** latest run was skipped, not failed — probably not worth filing

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("Docs", "CI")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Docs (`.github/workflows/docs.yml`)

- Latest run on `main`: https://github.com/openclaw/openclaw/actions/runs/47372901246 — dark (conclusion: `skipped`), 2026-12-04 16:10 UTC
- Dark since: 2026-11-29 19:32 UTC (first run of the current streak)
- Likely cause: run skipped

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/openclaw/openclaw/actions/runs/48337188927 — dark (conclusion: `failure`), 2026-12-09 15:30 UTC
- Dark since: 2026-12-04 16:10 UTC (first run of the current streak)
- Job / step: `control-ui-performance` → `Check Control UI performance`
- Likely cause: [ELIFECYCLE] Command failed with exit code 1.

<details><summary>End of the job log</summary>

```
    uk: 154203 B gzip (base 18225 B + config hints 135978 B; cap 307200 B; headroom 152997 B)
    vi: 129918 B gzip (base 16033 B + config hints 113885 B; cap 307200 B; headroom 177282 B)
    zh-CN: 125047 B gzip (base 15596 B + config hints 109451 B; cap 307200 B; headroom 182153 B)
    zh-TW: 126515 B gzip (base 15726 B + config hints 110789 B; cap 307200 B; headroom 180685 B)
  violations:
    - total CSS raw: 1759.2 KiB exceeds 1758.9 KiB
[ELIFECYCLE] Command failed with exit code 1.
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining openclaw!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
