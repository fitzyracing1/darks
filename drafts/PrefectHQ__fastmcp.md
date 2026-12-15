<!-- dark-draft: PrefectHQ/fastmcp -->
<!-- draft-state: ready -->
# Upstream issue draft: PrefectHQ/fastmcp

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/PrefectHQ/fastmcp/issues/new
- **Stars:** 28994 · **Generated:** 2026-12-15T12:46:19.302Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Skipped: upstream already tracking

- Upgrade checks (`.github/workflows/run-upgrade-checks.yml`): [issue #7394](https://github.com/PrefectHQ/fastmcp/issues/7394) "Upgrade checks failing on main branch"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("PBT campaign", "CI")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### PBT campaign (`.github/workflows/pbt-campaign.yml`)

- Latest run on `main`: https://github.com/PrefectHQ/fastmcp/actions/runs/49487933657 — dark (conclusion: `cancelled`), 2026-12-15 07:26 UTC
- Dark since: 2026-12-15 07:26 UTC (first run of the current streak)
- Job / step: `campaign` → `Hunt`
- Likely cause: The job has exceeded the maximum execution time of 20m0s

<details><summary>End of the job log</summary>

```
 + watchfiles==1.2.0
 + wcwidth==0.8.2
 + websockets==16.1.1
##[end-action id=__self.__run;outcome=success;conclusion=success;duration_ms=4764]
Cache not found for input keys: pbt-db-49487933657-1, pbt-db-
bringing up nodes...
bringing up nodes...
##[error]The operation was canceled.
```

</details>

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/PrefectHQ/fastmcp/actions/runs/49492359891 — dark (conclusion: `failure`), 2026-12-15 07:55 UTC
- Dark since: 2026-12-15 07:55 UTC (first run of the current streak)
- Job / step: `TypeScript / TS tests: Node 22.22` → `Unit & integration tests`
- Likely cause: Error: Test timed out in 10000ms. (ts/tests/server/verification-availability.test.ts:120)

<details><summary>End of the job log</summary>

```
    121|     for (const headers of [false, true]) {
    122|       const upstream = await fixture(res => { if (headers) res.writeHe…
⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯[1/1]⎯
 Test Files  1 failed | 69 passed | 1 skipped (71)
      Tests  1 failed | 1845 passed | 6 skipped | 9 todo (1861)
   Start at  07:55:45
   Duration  78.09s (transform 1.61s, setup 0ms, import 19.37s, tests 114.66s, environment 1.25s)
##[error]Error: Test timed out in 10000ms.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining fastmcp!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
