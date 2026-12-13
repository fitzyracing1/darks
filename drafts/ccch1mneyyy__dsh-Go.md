<!-- dark-draft: ccch1mneyyy/dsh-Go -->
<!-- draft-state: ready -->
# Upstream issue draft: ccch1mneyyy/dsh-Go

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/ccch1mneyyy/dsh-Go/issues/new
- **Stars:** 50136 · **Generated:** 2026-12-13T06:48:57.839Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "iOS compile" workflow failing on main since 2026-12-12
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **iOS compile** workflow (`.github/workflows/ios-compile.yml`) on `main` has been failing since 2026-12-12. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/ccch1mneyyy/dsh-Go/actions/runs/49069126070 — dark (conclusion: `failure`), 2026-12-13 04:56 UTC
- Dark since: 2026-12-12 16:19 UTC (first run of the current streak)
- Job / step: `engine` → `Run a round on the simulator`
- Likely cause: searchd EXC_CRASH SIGABRT  Abort trap: 6 | libsystem_kernel.dylib __pthread_kill+8 | libsystem_pthread.dylib pthread_kill+264 | libsystem_c.dylib abort+116 | libsystem_c.dylib abort_report_np+80 | SpotlightIndex __si_indexingWatchdogInit_bl

<details><summary>End of the job log</summary>

```
    "[ready] http://127.0.0.1:50132",
    "[stdout] dsh web: http://127.0.0.1:50132/?token=[redacted]
    "{\"kind\":\"exit\",\"stream\":\"\",\"line\":\"\",\"baseUrl\":\"\",\"token\":\"\",\"errorCode\":\"\",\"message\":\"\",\"exitCode\":0}",
    "[smoke exited] 0"
  ]
}
##[notice]{"status":"ROUND_PASSED","stage":"restart","readyMs":20407,"restart":"not-run","approvals":4,"phoneEndpoint":true,"phoneTools":13,"browserTools":11,"systemTools":8,"modelRequests":["write","edit","read","grep"…
##[error]mux closed
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining dsh-Go!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
