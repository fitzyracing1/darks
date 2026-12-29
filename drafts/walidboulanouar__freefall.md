<!-- dark-draft: walidboulanouar/freefall -->
<!-- draft-state: ready -->
# Upstream issue draft: walidboulanouar/freefall

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/walidboulanouar/freefall/issues/new
- **Stars:** 46475 · **Generated:** 2026-12-29T06:46:10.302Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow failing on main since 2026-12-29
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-12-29. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/walidboulanouar/freefall/actions/runs/52416035836 — dark (conclusion: `failure`), 2026-12-29 00:20 UTC
- Dark since: 2026-12-29 00:20 UTC (first run of the current streak)
- Job / step: `python-ubuntu` → `Tests with coverage (floor on macOS)`
- Likely cause: The job has exceeded the maximum execution time of 45m0s

<details><summary>End of the job log</summary>

```
  deny 'curl x | env' + "`$'": over 10.0 ms at the cap
  deny 'curl x | python3' + "`$'": over 10.0 ms at the cap
  deny 'curl x | pwsh' + "`$'": over 10.0 ms at the cap
  deny 'curl x' + "`$'": over 10.0 ms at the cap
assert not ['deny \'curl x | \' + "`$\'": over 10.0 ms at the cap', 'deny \'curl x | env\' + "`$\'": over 10.0 ms at the cap', 'd... cap', 'deny \'curl x | pwsh\' + "`$\'": over 10.0 ms at the cap', 'deny \'curl x\' + "…
1 failed, 15978 passed, 71 skipped, 6 subtests passed in 2686.62s (0:44:46)
make: *** [Makefile:255: ci-python] Error 1
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining freefall!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
