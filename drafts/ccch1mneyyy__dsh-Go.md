<!-- dark-draft: ccch1mneyyy/dsh-Go -->
<!-- draft-state: ready -->
# Upstream issue draft: ccch1mneyyy/dsh-Go

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/ccch1mneyyy/dsh-Go/issues/new
- **Stars:** 68729 · **Generated:** 2026-12-21T18:37:09.029Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("iOS compile", "CI")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### iOS compile (`.github/workflows/ios-compile.yml`)

- Latest run on `main`: https://github.com/ccch1mneyyy/dsh-Go/actions/runs/50834439274 — dark (conclusion: `failure`), 2026-12-21 15:29 UTC
- Dark since: 2026-12-17 03:32 UTC (first run of the current streak)
- Job / step: `engine` → `Capture the native pet renderer in the simulator`
- Likely cause: searchd EXC_CRASH SIGABRT  Abort trap: 6 | libsystem_kernel.dylib __pthread_kill+8 | libsystem_pthread.dylib pthread_kill+264 | libsystem_c.dylib abort+116 | libsystem_c.dylib abort_report_np+80 | SpotlightIndex __si_indexingWatchdogInit_bl

<details><summary>End of the job log</summary>

```
/Users/runner/work/dsh-Go/dsh-Go/app/ios/Runner/PetOverlay/PetOverlayFrameRenderer.swift:168:5: error: cannot find 'AppLocalizer' in scope
166 |
167 |   private static var pausedLine: String {
168 |     AppLocalizer.string("Paused · Return to DSH Go to continue or stop")
    |     `- error: cannot find 'AppLocalizer' in scope
169 |   }
170 | }
##[error]Process completed with exit code 1.
```

</details>

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/ccch1mneyyy/dsh-Go/actions/runs/50834439362 — dark (conclusion: `failure`), 2026-12-21 15:29 UTC
- Dark since: 2026-12-21 15:29 UTC (first run of the current streak)
- Job / step: `Runtime, bridge and memory replay` → `Route guard and native bridge against a real host`
- Likely cause: == native (empty): 11 passed, 0 failed

<details><summary>End of the job log</summary>

```
  PASS contributions -> 200, plugins []
  PASS limits and bridge 0.5.0 present
  PASS capabilities and contributions use the same implementation version
  PASS view of a missing plugin -> 404 not-found
  PASS stream still answers hello
  PASS inventory unaffected (routeGuard=true)
== native (empty): 11 passed, 0 failed
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining dsh-Go!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
