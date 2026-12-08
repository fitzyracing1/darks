<!-- dark-draft: ChromeDevTools/chrome-devtools-mcp -->
<!-- draft-state: ready -->
# Upstream issue draft: ChromeDevTools/chrome-devtools-mcp

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/ChromeDevTools/chrome-devtools-mcp/issues/new
- **Stars:** 62004 · **Generated:** 2026-12-08T12:45:02.939Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("Compile and run tests", "Memory leak tests")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Compile and run tests (`.github/workflows/run-tests.yml`)

- Latest run on `main`: https://github.com/ChromeDevTools/chrome-devtools-mcp/actions/runs/48058614141 — dark (conclusion: `failure`), 2026-12-08 12:20 UTC
- Dark since: 2026-12-08 12:17 UTC (first run of the current streak)
- Job / step: `Tests on macos-latest with node 24` → `Run tests`
- Likely cause: 'test failed'

<details><summary>End of the job log</summary>

```
  'test failed'
test at ../out/Default/gen/for_agents/tests/e2e/lazy-startup.test.js:1:1
✖ ../out/Default/gen/for_agents/tests/e2e/lazy-startup.test.js (49.991375ms)
  'test failed'
test at ../out/Default/gen/for_agents/tests/index.test.js:1:1
✖ ../out/Default/gen/for_agents/tests/index.test.js (48.960584ms)
  'test failed'
##[error]Process completed with exit code 1.
```

</details>

### Memory leak tests (`.github/workflows/test-memory-leaks.yml`)

- Latest run on `main`: https://github.com/ChromeDevTools/chrome-devtools-mcp/actions/runs/48058614167 — dark (conclusion: `failure`), 2026-12-08 12:20 UTC
- Dark since: 2026-12-08 12:17 UTC (first run of the current streak)
- Job / step: `Check for memory leaks` → `Check idle memory footprint`
- Likely cause: [no-usage-statistics] median private 37.29 MiB, budget 38.00 MiB (1 process(es), RSS 84.93 MiB, PSS 59.63 MiB, private 37.29 MiB, swap 0.00 MiB)

<details><summary>End of the job log</summary>

```
  pid 12644: RSS 85.78 MiB, PSS 60.46 MiB, private 38.12 MiB: chrome-devtools-mcp
[no-usage-statistics] median over 3 launch(es): 1 process(es), RSS 84.93 MiB, PSS 59.63 MiB, private 37.29 MiB, swap 0.00 MiB
Report: /home/runner/work/chrome-devtools-mcp/chrome-devtools-mcp/devtools-frontend/for_agents/mcp-footprint-profiles/2026-12-08T12-23-43-252Z/footprint.json
[default] median private 41.45 MiB, budget 40.00 MiB (1 process(es), RSS 92.91 MiB, PSS 65.68 MiB, private 41.45 MiB, swap 0.00 MiB): exceeds the budget.
Idle private memory exceeded the budget for one or more configurations.
=== Summary ===
[no-usage-statistics] median private 37.29 MiB, budget 38.00 MiB (1 process(es), RSS 84.93 MiB, PSS 59.63 MiB, private 37.29 MiB, swap 0.00 MiB)
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining chrome-devtools-mcp!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
