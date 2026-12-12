<!-- dark-draft: PrefectHQ/fastmcp -->
<!-- draft-state: ready -->
# Upstream issue draft: PrefectHQ/fastmcp

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/PrefectHQ/fastmcp/issues/new
- **Stars:** 28947 · **Generated:** 2026-12-12T06:49:45.236Z
- Nothing in this file has been sent anywhere.

## Skipped: upstream already tracking

- Upgrade checks (`.github/workflows/run-upgrade-checks.yml`): [issue #7266](https://github.com/PrefectHQ/fastmcp/issues/7266) "Upgrade checks failing on main branch"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Downstream smoke" workflow failing on main since 2026-12-11
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Downstream smoke** workflow (`.github/workflows/run-downstream-smoke.yml`) on `main` has been failing since 2026-12-11. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/PrefectHQ/fastmcp/actions/runs/48920186774 — dark (conclusion: `failure`), 2026-12-12 02:36 UTC
- Dark since: 2026-12-11 02:37 UTC (first run of the current streak)
- Job / step: `pydantic-ai test suite` → `Run pydantic-ai's MCP tests`
- Likely cause: 2 failed

<details><summary>End of the job log</summary>

```
│  tests/test…  │  TestMCPToo…  │  869          │  903         │  TimeoutErr…  │
└───────────────┴───────────────┴───────────────┴──────────────┴───────────────┘
Results (627.30s):
         2 failed
       266 passed
         2 skipped
         1 deselected
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining fastmcp!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
