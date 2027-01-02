<!-- dark-draft: DeusData/codebase-memory-mcp -->
<!-- draft-state: ready -->
# Upstream issue draft: DeusData/codebase-memory-mcp

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/DeusData/codebase-memory-mcp/issues/new
- **Stars:** 50557 · **Generated:** 2027-01-02T12:36:41.080Z
- Nothing in this file has been sent anywhere.

## Skipped: upstream already tracking

- Cache warm (`.github/workflows/cache-warm.yml`): [issue #3788](https://github.com/DeusData/codebase-memory-mcp/issues/3788) "CI: "Cache warm" has failed every night since December 13, ccache is not installed on macos-15-intel"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Release" workflow failing on main since 2026-12-24
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Release** workflow (`.github/workflows/release.yml`) on `main` has been failing since 2026-12-24. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/DeusData/codebase-memory-mcp/actions/runs/53032510953 — dark (conclusion: `failure`), 2026-12-31 20:21 UTC
- Dark since: 2026-12-24 20:21 UTC (first run of the current streak)
- Job / step: `test / test-windows (windows-11-arm, CLANGARM64, aarch64, 2/4)` → `Test`
- Likely cause: failing-suite logs kept in build/c/test-logs/failed (1 suite log(s) + results.txt)

<details><summary>End of the job log</summary>

```
  37 passed, 1 failed, 25 skipped
────────────────────────────────────────────
────────────────────────────────────────────
  3430 passed, 1 failed, 67 skipped  (222 suites, 4 jobs)
────────────────────────────────────────────
failing-suite logs kept in build/c/test-logs/failed (1 suite log(s) + results.txt)
make: *** [Makefile.cbm:1327: test-par] Error 1
##[error]Process completed with exit code 2.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining codebase-memory-mcp!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
