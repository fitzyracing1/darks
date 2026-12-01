<!-- dark-draft: microsoft/playwright-mcp -->
<!-- draft-state: ready -->
# Upstream issue draft: microsoft/playwright-mcp

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/microsoft/playwright-mcp/issues/new
- **Stars:** 40360 · **Generated:** 2026-12-01T01:12:16.654Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow failing on main since 2026-11-30
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-11-30. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/microsoft/playwright-mcp/actions/runs/46403059535 — dark (conclusion: `failure`), 2026-11-30 10:46 UTC
- Dark since: 2026-11-30 10:46 UTC (first run of the current streak)
- Job / step: `test (windows-latest)` → `Run playwright-mcp tests`
- Likely cause: 1 failed

<details><summary>End of the job log</summary>

```
      36 |     snapshot: expect.stringContaining(`- button \"Submit\" [ref=e2]`),
      37 |   });
        at D:\a\playwright-mcp\playwright-mcp\tests\click.spec.ts:34:7
    Error Context: test-results\click-browser-click-chrome\error-context.md
  1 failed
    [chrome] › tests\click.spec.ts:19:1 › browser_click ────────────────────────────────────────────
  8 passed (34.9s)
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining playwright-mcp!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
