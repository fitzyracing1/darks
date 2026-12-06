<!-- dark-draft: l0ng-ai/openidea -->
<!-- draft-state: ready -->
# Upstream issue draft: l0ng-ai/openidea

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/l0ng-ai/openidea/issues/new
- **Stars:** 12952 · **Generated:** 2026-12-06T06:43:27.750Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow getting cancelled on main since 2026-12-01
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been getting cancelled since 2026-12-01. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/l0ng-ai/openidea/actions/runs/47598558692 — dark (conclusion: `cancelled`), 2026-12-06 02:30 UTC
- Dark since: 2026-12-01 23:27 UTC (first run of the current streak)
- Job / step: `Frontend` → `Run pnpm test`
- Likely cause: The job has exceeded the maximum execution time of 30m0s

<details><summary>End of the job log</summary>

```
 ✓ src/features/settings/languages/mavenThreads.test.ts (1 test) 4ms
 Test Files  1659 passed | 4 skipped (1663)
      Tests  21242 passed | 40 skipped (21282)
   Start at  02:54:45
   Duration  1753.53s (tests 36%, environment 30%, import 21%, setup 7%, transform 6%)
    Isolate  1663 workers spawned · ~1.08s startup each (spawn + environment, per file)
             at least ~597.08s faster with isolate: false — reuses workers across files instead of one per file
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining openidea!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
