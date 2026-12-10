<!-- dark-draft: PrefectHQ/fastmcp -->
<!-- draft-state: ready -->
# Upstream issue draft: PrefectHQ/fastmcp

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/PrefectHQ/fastmcp/issues/new
- **Stars:** 28930 · **Generated:** 2026-12-10T12:49:41.247Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("TypeScript release", "Downstream smoke", "PBT campaign")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### TypeScript release (`.github/workflows/ts-release.yml`)

- Latest run on `main`: https://github.com/PrefectHQ/fastmcp/actions/runs/48378772752 — dark (conclusion: `failure`), 2026-12-09 18:50 UTC
- Dark since: 2026-12-09 18:50 UTC (first run of the current streak)
- Job / step: `TS release` → `Create Release PR or publish to npm`
- Likely cause: The process '/opt/hostedtoolcache/node/22.23.5/x64/bin/npx' failed with exit code 1

<details><summary>End of the job log</summary>

```
    at Command.checkUnknownOptions (file:///home/runner/work/fastmcp/fastmcp/node_modules/@changesets/cli/node_modules/cac/dist/index.js:372:129)
    at CAC.runMatchedCommand (file:///home/runner/work/fastmcp/fastmcp/node_modules/@changesets/cli/node_modules/cac/dist/index.js:616:11)
    at file:///home/runner/work/fastmcp/fastmcp/node_modules/@changesets/cli/dist/index.mjs:114:12
    at ModuleJob.run (node:internal/modules/esm/module_job:343:25)
    at async onImport.tracePromise.__proto__ (node:internal/modules/esm/loader:681:26)
    at async file:///home/runner/work/fastmcp/fastmcp/node_modules/@changesets/cli/bin.js:9:1
🦋 Exited with code 1
##[error]The process '/opt/hostedtoolcache/node/22.23.5/x64/bin/npx' failed with exit code 1
```

</details>

### Downstream smoke (`.github/workflows/run-downstream-smoke.yml`)

- Latest run on `main`: https://github.com/PrefectHQ/fastmcp/actions/runs/48457982740 — dark (conclusion: `failure`), 2026-12-10 02:37 UTC
- Dark since: 2026-12-10 02:37 UTC (first run of the current streak)
- Job / step: `pydantic-ai test suite` → `Run pydantic-ai's MCP tests`
- Likely cause: 2 failed

<details><summary>End of the job log</summary>

```
│  tests/test…  │  TestMCPToo…  │  861          │  895         │  TimeoutErr…  │
└───────────────┴───────────────┴───────────────┴──────────────┴───────────────┘
Results (638.45s):
         2 failed
       261 passed
         2 skipped
         1 deselected
##[error]Process completed with exit code 1.
```

</details>

### PBT campaign (`.github/workflows/pbt-campaign.yml`)

- Latest run on `main`: https://github.com/PrefectHQ/fastmcp/actions/runs/48495660381 — dark (conclusion: `cancelled`), 2026-12-10 07:26 UTC
- Dark since: 2026-12-10 07:26 UTC (first run of the current streak)
- Job / step: `campaign` → `Hunt`
- Likely cause: The job has exceeded the maximum execution time of 20m0s

<details><summary>End of the job log</summary>

```
 + watchfiles==1.2.0
 + wcwidth==0.8.2
 + websockets==16.1.1
##[end-action id=__self.__run;outcome=success;conclusion=success;duration_ms=4499]
Cache not found for input keys: pbt-db-48495660381-1, pbt-db-
bringing up nodes...
bringing up nodes...
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining fastmcp!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
