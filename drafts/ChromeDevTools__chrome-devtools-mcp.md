<!-- dark-draft: ChromeDevTools/chrome-devtools-mcp -->
<!-- draft-state: ready -->
# Upstream issue draft: ChromeDevTools/chrome-devtools-mcp

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/ChromeDevTools/chrome-devtools-mcp/issues/new
- **Stars:** 64891 · **Generated:** 2026-12-28T12:40:59.302Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Compile and run tests" workflow failing on main since 2026-12-28
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Compile and run tests** workflow (`.github/workflows/run-tests.yml`) on `main` has been failing since 2026-12-28. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/ChromeDevTools/chrome-devtools-mcp/actions/runs/52274476075 — dark (conclusion: `failure`), 2026-12-28 10:19 UTC
- Dark since: 2026-12-28 10:19 UTC (first run of the current streak)
- Job / step: `Tests on ubuntu-latest with node 24` → `Run tests`
- Likely cause: expected: true,

<details><summary>End of the job log</summary>

```
    generatedMessage: true,
    code: 'ERR_ASSERTION',
    actual: undefined,
    expected: true,
    operator: '==',
    diff: 'simple'
  }
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining chrome-devtools-mcp!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
