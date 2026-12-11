<!-- dark-draft: googleapis/mcp-toolbox -->
<!-- draft-state: ready -->
# Upstream issue draft: googleapis/mcp-toolbox

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/googleapis/mcp-toolbox/issues/new
- **Stars:** 17196 · **Generated:** 2026-12-11T01:00:55.349Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "tests" workflow failing on main since 2026-12-11
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **tests** workflow (`.github/workflows/tests.yaml`) on `main` has been failing since 2026-12-11. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/googleapis/mcp-toolbox/actions/runs/48680647781 — dark (conclusion: `failure`), 2026-12-11 00:20 UTC
- Dark since: 2026-12-11 00:20 UTC (first run of the current streak)
- Job / step: `unit tests (macos-latest)` → `Run tests without coverage`
- Likely cause: FAIL

<details><summary>End of the job log</summary>

```
    --- PASS: TestGenerateScriptContent/script_with_optional_vars (0.00s)
    --- PASS: TestGenerateScriptContent/npx_mode_script (0.00s)
    --- PASS: TestGenerateScriptContent/claude_code_script (0.00s)
    --- PASS: TestGenerateScriptContent/codex_ci_script (0.00s)
PASS
ok  	github.com/googleapis/mcp-toolbox/cmd/internal/skills	1.133s
FAIL
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining mcp-toolbox!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
