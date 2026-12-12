<!-- dark-draft: PrefectHQ/fastmcp -->
<!-- draft-state: ready -->
# Upstream issue draft: PrefectHQ/fastmcp

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/PrefectHQ/fastmcp/issues/new
- **Stars:** 28945 · **Generated:** 2026-12-12T00:59:08.209Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Downstream smoke" workflow failing on main since 2026-12-11
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Downstream smoke** workflow (`.github/workflows/run-downstream-smoke.yml`) on `main` has been failing since 2026-12-11. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/PrefectHQ/fastmcp/actions/runs/48900868029 — dark (conclusion: `failure`), 2026-12-11 23:48 UTC
- Dark since: 2026-12-11 02:37 UTC (first run of the current streak)
- Job / step: `pydantic-ai test suite` → `Run pydantic-ai's MCP tests`
- Likely cause: ModuleNotFoundError: No module named 'opentelemetry.sdk._logs._internal'

<details><summary>End of the job log</summary>

```
    from ..config import REGIONS, LogfireCredentials, get_base_url_from_token
  File "/home/runner/work/fastmcp/fastmcp/pydantic-ai/.venv/lib/python3.13/site-packages/_pytest/assertion/rewrite.py", line 188, in exec_module
    exec(co, module.__dict__)
    ~~~~^^^^^^^^^^^^^^^^^^^^^
  File "/home/runner/work/fastmcp/fastmcp/pydantic-ai/.venv/lib/python3.13/site-packages/logfire/_internal/config.py", line 37, in <module>
    from opentelemetry.sdk._logs._internal import SynchronousMultiLogRecordProcessor
ModuleNotFoundError: No module named 'opentelemetry.sdk._logs._internal'
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining fastmcp!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
