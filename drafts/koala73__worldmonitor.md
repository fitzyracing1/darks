<!-- dark-draft: koala73/worldmonitor -->
<!-- draft-state: ready -->
# Upstream issue draft: koala73/worldmonitor

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/koala73/worldmonitor/issues/new
- **Stars:** 96254 · **Generated:** 2026-12-27T06:41:00.095Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: "Test" workflow getting cancelled on main since 2026-12-27
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Test** workflow (`.github/workflows/test.yml`) on `main` has been getting cancelled since 2026-12-27. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/koala73/worldmonitor/actions/runs/52068820101 — dark (conclusion: `cancelled`), 2026-12-27 06:27 UTC
- Dark since: 2026-12-27 06:24 UTC (first run of the current streak)
- Job / step: `sidecar`
- Likely cause: Canceling since a higher priority waiting request for test-main exists

<details><summary>End of the job log</summary>

```
# suites 12
# pass 703
# fail 0
# cancelled 0
# skipped 0
# todo 0
# duration_ms 26982.098659
shipped sidecar routes: 0 failed of 70 (1 exempt as cloud-only) on Node v22.23.5
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining worldmonitor!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
