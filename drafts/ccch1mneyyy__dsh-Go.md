<!-- dark-draft: ccch1mneyyy/dsh-Go -->
<!-- draft-state: ready -->
# Upstream issue draft: ccch1mneyyy/dsh-Go

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/ccch1mneyyy/dsh-Go/issues/new
- **Stars:** 70827 · **Generated:** 2026-12-23T06:44:08.805Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("iOS compile", "CI")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### iOS compile (`.github/workflows/ios-compile.yml`)

- Latest run on `main`: https://github.com/ccch1mneyyy/dsh-Go/actions/runs/51226175259 — dark (conclusion: `failure`), 2026-12-23 02:15 UTC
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

- Latest run on `main`: https://github.com/ccch1mneyyy/dsh-Go/actions/runs/51226175520 — dark (conclusion: `failure`), 2026-12-23 02:15 UTC
- Dark since: 2026-12-21 15:29 UTC (first run of the current streak)
- Job / step: `Flutter 8` → `Test this shard's files one by one`
- Likely cause: 1839 tests passed, 3 failed, 232 skipped.

<details><summary>End of the job log</summary>

```
✅ /home/runner/work/dsh-Go/dsh-Go/app/test/ui/workshop/workshop_publish_test.dart: letting go of the local record an unknown result with its dialog and its refusal fits 360dp at 1.3×
✅ /home/runner/work/dsh-Go/dsh-Go/app/test/ui/workshop/workshop_publish_test.dart: letting go of the local record a result with its record kept with its dialog and its refusal fits 360dp at 1.3×
✅ /home/runner/work/dsh-Go/dsh-Go/app/test/ui/workshop/workshop_publish_test.dart: narrow screen, large type disclosure fits 360dp at 1.3×
✅ /home/runner/work/dsh-Go/dsh-Go/app/test/ui/workshop/workshop_publish_test.dart: narrow screen, large type form with every error fits 360dp at 1.3×
✅ /home/runner/work/dsh-Go/dsh-Go/app/test/ui/workshop/workshop_publish_test.dart: narrow screen, large type packed result fits 360dp at 1.3×
✅ /home/runner/work/dsh-Go/dsh-Go/app/test/ui/workshop/workshop_publish_test.dart: narrow screen, large type unknown result fits 360dp at 1.3×
✅ /home/runner/work/dsh-Go/dsh-Go/app/test/ui/workshop/workshop_publish_test.dart: theme source prefills description, tags, bilingual title, category, and allows recommended tag chips
##[error]1839 tests passed, 3 failed, 232 skipped.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining dsh-Go!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
