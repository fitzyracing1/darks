<!-- dark-draft: zhouxiaoka/autoclip -->
<!-- draft-state: ready -->
# Upstream issue draft: zhouxiaoka/autoclip

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/zhouxiaoka/autoclip/issues/new
- **Stars:** 23712 · **Generated:** 2026-12-10T18:47:19.002Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow failing on main since 2026-12-10
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-12-10. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/zhouxiaoka/autoclip/actions/runs/48598443021 — dark (conclusion: `failure`), 2026-12-10 16:53 UTC
- Dark since: 2026-12-10 16:53 UTC (first run of the current streak)
- Job / step: `Backend tests (shard 1/4)` → `Install video test runtime`
- Likely cause: No files were found with the provided path: quality/backend-shard-1.json. No artifacts will be uploaded.

<details><summary>End of the job log</summary>

```
Fetched 401 kB in 0s (1772 kB/s)
Reading package lists...
Reading package lists...
Building dependency tree...
Reading state information...
E: Unable to locate package ffmpeg
E: Unable to locate package fonts-noto-cjk
##[error]Process completed with exit code 100.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining autoclip!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
