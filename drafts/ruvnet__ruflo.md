<!-- dark-draft: ruvnet/ruflo -->
<!-- draft-state: ready -->
# Upstream issue draft: ruvnet/ruflo

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/ruvnet/ruflo/issues/new
- **Stars:** 85838 · **Generated:** 2026-12-31T18:36:31.521Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("AIDefence tests", "V3 CI/CD Pipeline")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### AIDefence tests (`.github/workflows/aidefence-tests.yml`)

- Latest run on `main`: https://github.com/ruvnet/ruflo/actions/runs/52979810336 — dark (conclusion: `failure`), 2026-12-31 14:14 UTC
- Dark since: 2026-12-31 14:14 UTC (first run of the current streak)
- Job / step: `AIDefence build + tests (real agentdb import)` → `Test`
- Likely cause: AssertionError: expected 10.215508999999997 to be less than 10 (v3/@claude-flow/aidefence/__tests__/threat-detection.test.ts:24)

<details><summary>End of the job log</summary>

```
     25|     });
     26|
⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯[1/1]⎯
 Test Files  1 failed | 7 passed (8)
      Tests  1 failed | 116 passed (117)
   Start at  14:15:36
   Duration  1.65s (transform 380ms, setup 0ms, import 917ms, tests 1.79s, environment 1ms)
##[error]AssertionError: expected 10.215508999999997 to be less than 10
```

</details>

### V3 CI/CD Pipeline (`.github/workflows/v3-ci.yml`)

- Latest run on `main`: https://github.com/ruvnet/ruflo/actions/runs/53014938684 — dark (conclusion: `failure`), 2026-12-31 18:13 UTC
- Dark since: 2026-12-31 18:13 UTC (first run of the current streak)
- Job / step: `Test V3 Packages` → `Run tests`
- Likely cause: Tests  1 failed | 13834 passed | 304 skipped | 1 todo (14140)

<details><summary>End of the job log</summary>

```
     61|   }, 60_000);
⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯[1/1]⎯
 Test Files  1 failed | 1101 passed | 14 skipped (1116)
      Tests  1 failed | 13834 passed | 304 skipped | 1 todo (14140)
   Start at  18:17:11
   Duration  496.92s (transform 30.57s, setup 15.67s, import 95.95s, tests 982.02s, environment 139ms)
JSON report written to /home/runner/work/_temp/vitest-report.json
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining ruflo!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
