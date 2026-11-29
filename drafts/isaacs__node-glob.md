<!-- dark-draft: isaacs/node-glob -->
<!-- draft-state: ready -->
# Upstream issue draft: isaacs/node-glob

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/isaacs/node-glob/issues/new
- **Stars:** 8711 · **Generated:** 2026-11-29T12:39:53.262Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow failing on main since 2026-11-29
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-11-29. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/isaacs/node-glob/actions/runs/46204857302 — dark (conclusion: `failure`), 2026-11-29 00:07 UTC
- Dark since: 2026-11-29 00:07 UTC (first run of the current streak)
- Job / step: `build (22.x, windows-latest, bash)` → `Run Tests`
- Likely cause: ubq: UBQ_COVERAGE_CHECK must be 0 or 1, not "off"

<details><summary>End of the job log</summary>

```
Done in 20ms
  dist\esm\index.min.js       93.2kb
  dist\esm\index.min.js.map  561.6kb
Done in 23ms
> glob@14.0.6 test
> ubq
ubq: UBQ_COVERAGE_CHECK must be 0 or 1, not "off"
##[error]Process completed with exit code 4.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining node-glob!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
