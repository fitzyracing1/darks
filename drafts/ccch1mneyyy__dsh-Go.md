<!-- dark-draft: ccch1mneyyy/dsh-Go -->
<!-- draft-state: ready -->
# Upstream issue draft: ccch1mneyyy/dsh-Go

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/ccch1mneyyy/dsh-Go/issues/new
- **Stars:** 67279 · **Generated:** 2026-12-21T00:57:22.137Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("iOS compile", "CI")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### iOS compile (`.github/workflows/ios-compile.yml`)

- Latest run on `main`: https://github.com/ccch1mneyyy/dsh-Go/actions/runs/50692268559 — dark (conclusion: `failure`), 2026-12-20 23:03 UTC
- Dark since: 2026-12-17 03:32 UTC (first run of the current streak)
- Job / step: `engine` → `Run the engine inside the app`
- Likely cause: searchd EXC_CRASH SIGABRT  Abort trap: 6 | libsystem_kernel.dylib __pthread_kill+8 | libsystem_pthread.dylib pthread_kill+264 | libsystem_c.dylib abort+116 | libsystem_c.dylib abort_report_np+80 | SpotlightIndex __si_indexingWatchdogInit_bl

<details><summary>End of the job log</summary>

```
{"step":"status","phase":"notInstalled","bundled":"ios-8b74eb2373983f3d3cc1fb1c","node":"24.22.1","error":null}
{"step":"install","ms":23731,"phase":"installed","progressEvents":197}
{"step":"install again","ms":7721,"phase":"installed"}
{"step":"start","ms":9412,"phase":"running","mode":"ios-embedded"}
{"step":"login","status":303,"cookie":true}
{"step":"capabilities","status":200,"v":1,"platform":"openharmony","shell":{"kind":"virtual","commands":["echo","cat","printf","ls","mkdir","mktemp","rmdir","touch","rm","cp","mv","ln","chmod","pwd","readlink","head","t…
{"step":"failed","error":"DshTransportException: POST /api/session/selectModel failed: Connection closed before full header was received","stack":"#0      DshConnection._exchange (package:dsh_client/src/connection.dart:…
##[error]DshTransportException: POST /api/session/selectModel failed: Connection closed before full header was received #0      DshConnection._exchange (package:dsh_client/src/connection.dart:738:7) | <asynchronous susp…
```

</details>

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/ccch1mneyyy/dsh-Go/actions/runs/50692268531 — dark (conclusion: `failure`), 2026-12-20 23:03 UTC
- Dark since: 2026-12-19 21:11 UTC (first run of the current streak)
- Job / step: `Flutter 5` → `Test this shard's files one by one`
- Likely cause: 1899 tests passed, 1 failed, 9 skipped.

<details><summary>End of the job log</summary>

```
✅ /home/runner/work/dsh-Go/dsh-Go/app/test/ui/workshop/workshop_publish_test.dart: letting go of the local record an unknown result with its dialog and its refusal fits 360dp at 1.3×
✅ /home/runner/work/dsh-Go/dsh-Go/app/test/ui/workshop/workshop_publish_test.dart: letting go of the local record a result with its record kept with its dialog and its refusal fits 360dp at 1.3×
✅ /home/runner/work/dsh-Go/dsh-Go/app/test/ui/workshop/workshop_publish_test.dart: narrow screen, large type disclosure fits 360dp at 1.3×
✅ /home/runner/work/dsh-Go/dsh-Go/app/test/ui/workshop/workshop_publish_test.dart: narrow screen, large type form with every error fits 360dp at 1.3×
✅ /home/runner/work/dsh-Go/dsh-Go/app/test/ui/workshop/workshop_publish_test.dart: narrow screen, large type packed result fits 360dp at 1.3×
✅ /home/runner/work/dsh-Go/dsh-Go/app/test/ui/workshop/workshop_publish_test.dart: narrow screen, large type unknown result fits 360dp at 1.3×
✅ /home/runner/work/dsh-Go/dsh-Go/app/test/ui/workshop/workshop_publish_test.dart: theme source prefills description, tags, bilingual title, category, and allows recommended tag chips
##[error]1899 tests passed, 1 failed, 9 skipped.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining dsh-Go!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
