<!-- dark-draft: PrefectHQ/fastmcp -->
<!-- draft-state: ready -->
# Upstream issue draft: PrefectHQ/fastmcp

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/PrefectHQ/fastmcp/issues/new
- **Stars:** 29104 · **Generated:** 2026-12-24T06:43:42.451Z
- Nothing in this file has been sent anywhere.

## Skipped: upstream already tracking

- Upgrade checks (`.github/workflows/run-upgrade-checks.yml`): [issue #7394](https://github.com/PrefectHQ/fastmcp/issues/7394) "Upgrade checks failing on main branch"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: "TypeScript MCP conformance nightly (main)" workflow failing on main since 2026-12-24
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **TypeScript MCP conformance nightly (main)** workflow (`.github/workflows/ts-conformance-nightly.yml`) on `main` has been failing since 2026-12-24. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/PrefectHQ/fastmcp/actions/runs/51526509424 — dark (conclusion: `failure`), 2026-12-24 06:26 UTC
- Dark since: 2026-12-24 06:26 UTC (first run of the current streak)
- Job / step: `TS MCP conformance vs main (server)` → `Run conformance (server, suite=all)`
- Likely cause: Unexpected failures detected: these are not in your expected-failures baseline.

<details><summary>End of the job log</summary>

```
  ~ input-required-result-result-type
  ~ input-required-result-tampered-state
  ~ input-required-result-capability-check
  ~ input-required-result-ignore-extra-params
Unexpected failures (not in baseline):
  ✗ json-schema-2020-12
Unexpected failures detected: these are not in your expected-failures baseline.
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining fastmcp!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
