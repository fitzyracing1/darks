<!-- dark-draft: DeusData/codebase-memory-mcp -->
<!-- draft-state: ready -->
# Upstream issue draft: DeusData/codebase-memory-mcp

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/DeusData/codebase-memory-mcp/issues/new
- **Stars:** 49695 · **Generated:** 2026-12-06T18:38:05.019Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 4 workflows dark on main ("test-impact-artifact", "Nightly Soak", "CodeQL SAST", +1 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### test-impact-artifact (`.github/workflows/test-impact-artifact.yml`)

- Latest run on `main`: https://github.com/DeusData/codebase-memory-mcp/actions/runs/47673820619 — dark (conclusion: `failure`), 2026-12-06 16:34 UTC
- Dark since: 2026-12-05 02:16 UTC (first run of the current streak)
- Job / step: `publish` → `Publish the bundle`
- Likely cause: test-impact publish: status 1: the graph of HEAD could not be built: frozen status 11, evidence 25, 208 file error(s): graph-ui/src/architecture/architecture-scenes.test.tsx 9-9

<details><summary>End of the job log</summary>

```
grammar_probe_c: 42 tests, 0 incomplete, exit 0, 0.8 s
grammar_probe_d: 75 tests, 0 incomplete, exit 0, 3.2 s
grammar_probe_e: 56 tests, 0 incomplete, exit 0, 2.1 s
grammar_probe_f: 206 tests, 0 incomplete, exit 0, 14.3 s
grammar_probe_g: 45 tests, 0 incomplete, exit 0, 1.7 s
map: 10943 tests, 325 incomplete, 29595 functions -> /tmp/tmp.rJPUwvVkLG/coverage
test-impact publish: status 1: the graph of HEAD could not be built: frozen status 11, evidence 25, 208 file error(s): graph-ui/src/architecture/architecture-scenes.test.tsx 9-9
##[error]Process completed with exit code 1.
```

</details>

### Nightly Soak (`.github/workflows/nightly-soak.yml`)

- Latest run on `main`: https://github.com/DeusData/codebase-memory-mcp/actions/runs/47596333118 — dark (conclusion: `cancelled`), 2026-12-06 02:04 UTC
- Dark since: 2026-12-06 02:04 UTC (first run of the current streak)
- Job / step: `soak / soak-quick (macos-15, darwin, arm64, cc, c++)` → `Soak legs (quick,query-leak, 240 min each)`
- Likely cause: The job has exceeded the maximum execution time of 6h0m0s

<details><summary>End of the job log</summary>

```
Generating test project (~200 files)...
OK: 377 files in test project
--- Phase 1: start server ---
OK: server running (pid=50118)
--- Phase 2: initial index ---
OK: baseline RSS=8716288 FDs=21
--- Phase 3: workload loop (240m) ---
##[error]The operation was canceled.
```

</details>

### CodeQL SAST (`.github/workflows/codeql.yml`)

- Latest run on `main`: https://github.com/DeusData/codebase-memory-mcp/actions/runs/47683991925 — dark (conclusion: `cancelled`), 2026-12-06 18:14 UTC
- Dark since: 2026-12-06 18:14 UTC (first run of the current streak)
- Job / step: `analyze (actions, none, codeql-actions)`
- Likely cause: Canceling since a higher priority waiting request for codeql-actions-refs/heads/main exists

### OpenSSF Scorecard (`.github/workflows/scorecard.yml`)

- Latest run on `main`: https://github.com/DeusData/codebase-memory-mcp/actions/runs/47683991924 — dark (conclusion: `cancelled`), 2026-12-06 18:14 UTC
- Dark since: 2026-12-06 18:14 UTC (first run of the current streak)
- Job / step: `scorecard`
- Likely cause: Canceling since a higher priority waiting request for scorecard-refs/heads/main exists

If this is already known or expected, feel free to close. Thanks for maintaining codebase-memory-mcp!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
