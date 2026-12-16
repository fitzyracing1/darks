<!-- dark-draft: l0ng-ai/openidea -->
<!-- draft-state: ready -->
# Upstream issue draft: l0ng-ai/openidea

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/l0ng-ai/openidea/issues/new
- **Stars:** 15083 · **Generated:** 2026-12-16T12:38:08.964Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow getting cancelled on main since 2026-12-01
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been getting cancelled since 2026-12-01. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/l0ng-ai/openidea/actions/runs/49765645946 — dark (conclusion: `cancelled`), 2026-12-16 09:36 UTC
- Dark since: 2026-12-01 23:27 UTC (first run of the current streak)
- Job / step: `Frontend` → `Run pnpm build`
- Likely cause: The job has exceeded the maximum execution time of 30m0s

<details><summary>End of the job log</summary>

```
 Test Files  1930 passed | 4 skipped (1934)
      Tests  25510 passed | 42 skipped (25552)
   Start at  11:19:15
   Duration  1689.66s (tests 36%, environment 28%, import 22%, transform 7%, setup 6%)
    Isolate  1934 workers spawned · ~829ms startup each (spawn + environment, per file)
             at least ~533.79s faster with isolate: false — reuses workers across files instead of one per file
$ node --max-old-space-size=4096 node_modules/typescript/bin/tsc --noEmit && vite build && node scripts/check-webkit.ts
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining openidea!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
