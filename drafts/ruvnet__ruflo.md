<!-- dark-draft: ruvnet/ruflo -->
<!-- draft-state: ready -->
# Upstream issue draft: ruvnet/ruflo

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/ruvnet/ruflo/issues/new
- **Stars:** 84688 · **Generated:** 2026-12-19T00:47:18.152Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("Clone Tracker (14-day rolling)", "CVE Audit Gate", "CI/CD Pipeline")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Clone Tracker (14-day rolling) (`.github/workflows/clone-tracker.yml`)

- Latest run on `main`: https://github.com/ruvnet/ruflo/actions/runs/49229883051 — dark (conclusion: `failure`), 2026-12-14 06:47 UTC
- Dark since: 2026-12-14 06:47 UTC (first run of the current streak)
- Job / step: `Snapshot clones for ruflo ecosystem` → `Run clone tracker`
- Likely cause: clone tracker: 5/5 repo(s) failed (ruvnet/ruflo, ruvnet/agentdb, ruvnet/agentic-flow, ruvnet/ruvector, ruvnet/ruv-FANN). Set the TRAFFIC_TOKEN secret (fine-grained PAT, Administration: read on these repos). No snapshot …

<details><summary>End of the job log</summary>

```
  [error] failed to fetch clones for ruvnet/agentic-flow: gh: Resource not accessible by integration (HTTP 403)
  ruvnet/agentic-flow      count=       0  uniques=     0
  [error] failed to fetch clones for ruvnet/ruvector: gh: Resource not accessible by integration (HTTP 403)
  ruvnet/ruvector          count=       0  uniques=     0
  [error] failed to fetch clones for ruvnet/ruv-FANN: gh: Resource not accessible by integration (HTTP 403)
  ruvnet/ruv-FANN          count=       0  uniques=     0
clone tracker: 5/5 repo(s) failed (ruvnet/ruflo, ruvnet/agentdb, ruvnet/agentic-flow, ruvnet/ruvector, ruvnet/ruv-FANN). Set the TRAFFIC_TOKEN secret (fine-grained PAT, Administration: read on these repos). No snapshot …
##[error]Process completed with exit code 1.
```

</details>

### CVE Audit Gate (`.github/workflows/cve-audit.yml`)

- Latest run on `main`: https://github.com/ruvnet/ruflo/actions/runs/50219863213 — dark (conclusion: `failure`), 2026-12-18 03:48 UTC
- Dark since: 2026-12-17 03:48 UTC (first run of the current streak)
- Job / step: `Audit v3 (critical-blocking)` → `npm audit v3 — critical gate (must be 0)`
- Likely cause: undici vulnerable to Denial of Service via unhandled exception in the decompress interceptor - https://github.com/advisories/GHSA-55wc-3pg8-jfw6

<details><summary>End of the job log</summary>

```
  Depends on vulnerable versions of zod
  node_modules/@claude-flow/plugin-gastown-bridge
121 vulnerabilities (2 low, 87 moderate, 31 high, 1 critical)
To address issues that do not require attention, run:
  npm audit fix
To address all issues (including breaking changes), run:
  npm audit fix --force
##[error]Process completed with exit code 1.
```

</details>

### CI/CD Pipeline (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/ruvnet/ruflo/actions/runs/50206891080 — dark (conclusion: `failure`), 2026-12-18 02:08 UTC
- Dark since: 2026-12-18 02:08 UTC (first run of the current streak)
- Job / step: `Test Suite (ubuntu-latest)` → `Run all tests`
- Likely cause: AssertionError: expected 'mock' to be 'onnx' // Object.is equality

<details><summary>End of the job log</summary>

```
  duration_ms: 1.680084
  ...
JSON report written to /home/runner/work/ruflo/ruflo/.test-results/vitest.json
CI test ratchet: FAILED — 1 unexpected failing file(s)
  + v3/@claude-flow/cli/__tests__/issue-5347-onnx-platform.test.ts
      ✗ loader reports the missing binding stays quiet when a bundled MiniLM fallback loads after the import failure
        AssertionError: expected 'mock' to be 'onnx' // Object.is equality
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining ruflo!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
