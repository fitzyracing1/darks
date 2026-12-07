<!-- dark-draft: ccch1mneyyy/dsh-Go -->
<!-- draft-state: ready -->
# Upstream issue draft: ccch1mneyyy/dsh-Go

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/ccch1mneyyy/dsh-Go/issues/new
- **Stars:** 39955 · **Generated:** 2026-12-07T12:45:08.988Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("CI", "iOS compile")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/ccch1mneyyy/dsh-Go/actions/runs/47801113051 — dark (conclusion: `failure`), 2026-12-07 10:32 UTC
- Dark since: 2026-12-07 05:22 UTC (first run of the current streak)
- Job / step: `Dart packages` → `Analyze and test the packages side by side`
- Likely cause: packages/dsh_client failed; its log is in the group above

<details><summary>End of the job log</summary>

```
Skip: set DSH_LIVE_URL to run live tests
⏭️ test/live_test.dart: live dsh web attachments: a staged file and an inline image come back on the user message (skipped)
Skip: set DSH_LIVE_URL to run live tests
⏭️ test/live_test.dart: live dsh web a text-only model refuses images with a reason; the same request goes through as a file (skipped)
Skip: set DSH_LIVE_URL to run live tests
⏭️ test/live_test.dart: live dsh web credentials set/describe/unset on a scratch ref (skipped)
Skip: set DSH_LIVE_URL to run live tests
##[error]2496 tests passed, 1 failed, 31 skipped.
```

</details>

### iOS compile (`.github/workflows/ios-compile.yml`)

- Latest run on `main`: https://github.com/ccch1mneyyy/dsh-Go/actions/runs/47801112918 — dark (conclusion: `failure`), 2026-12-07 10:32 UTC
- Dark since: 2026-12-07 09:33 UTC (first run of the current streak)
- Job / step: `engine` → `Run real guest tools through the simulator approval chain`
- Likely cause: searchd EXC_CRASH SIGABRT  Abort trap: 6 | libsystem_kernel.dylib __pthread_kill+8 | libsystem_pthread.dylib pthread_kill+264 | libsystem_c.dylib abort+116 | libsystem_c.dylib abort_report_np+80 | SpotlightIndex __si_indexingWatchdogInit_bl

<details><summary>End of the job log</summary>

```
      "pendingBytes": 0,
      "pendingOversized": false,
      "pendingTextWithheld": false
    }
  },
  "error": "mux-close"
}
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining dsh-Go!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
