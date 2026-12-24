<!-- dark-draft: l0ng-ai/openidea -->
<!-- draft-state: ready -->
# Upstream issue draft: l0ng-ai/openidea

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/l0ng-ai/openidea/issues/new
- **Stars:** 17001 · **Generated:** 2026-12-24T18:36:16.920Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("CI", "Language smoke")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/l0ng-ai/openidea/actions/runs/51640153078 — dark (conclusion: `cancelled`), 2026-12-24 18:04 UTC
- Dark since: 2026-12-01 23:27 UTC (first run of the current streak)
- Likely cause: run cancelled

### Language smoke (`.github/workflows/language-smoke.yml`)

- Latest run on `main`: https://github.com/l0ng-ai/openidea/actions/runs/51636977635 — dark (conclusion: `failure`), 2026-12-24 17:43 UTC
- Dark since: 2026-12-22 02:50 UTC (first run of the current streak)
- Job / step: `Language smoke (jvm)` → `Code intelligence and project smoke`
- Likely cause: test result: ok. 2 passed; 0 failed; 0 ignored; 0 measured; 10 filtered out; finished in 29.68s

<details><summary>End of the job log</summary>

```
failures:
    kotlin
test result: FAILED. 0 passed; 1 failed; 0 ignored; 0 measured; 18 filtered out; finished in 420.36s
running 2 tests
test gradle_sync ... ok
test android_gradle_sync ... ok
test result: ok. 2 passed; 0 failed; 0 ignored; 0 measured; 10 filtered out; finished in 29.68s
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining openidea!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
