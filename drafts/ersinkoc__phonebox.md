<!-- dark-draft: ersinkoc/phonebox -->
<!-- draft-state: ready -->
# Upstream issue draft: ersinkoc/phonebox

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/ersinkoc/phonebox/issues/new
- **Stars:** 17348 · **Generated:** 2026-12-17T00:49:18.339Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "build" workflow failing on main since 2026-12-16
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **build** workflow (`.github/workflows/build.yml`) on `main` has been failing since 2026-12-16. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/ersinkoc/phonebox/actions/runs/49930221305 — dark (conclusion: `failure`), 2026-12-16 23:19 UTC
- Dark since: 2026-12-16 16:53 UTC (first run of the current streak)
- Job / step: `Agent (win-x64)` → `Unit tests`
- Likely cause: Failed!  - Failed:     1, Passed:  7822, Skipped:     0, Total:  7823, Duration: 4 m 15 s - PhoneBox.Agent.Tests.dll (net10.0)

<details><summary>End of the job log</summary>

```
   Assert.Equal() Failure: Values differ
Expected: Tuple (503, "no-ffmpeg")
Actual:   Tuple (503, "starting")
  Stack Trace:
     at BambuCameraTests.APrinterWithoutFfmpegIsToldSo() in D:\a\phonebox\phonebox\agent\PhoneBox.Agent.Tests\BambuCameraTests.cs:line 416
--- End of stack trace from previous location ---
Failed!  - Failed:     1, Passed:  7822, Skipped:     0, Total:  7823, Duration: 4 m 15 s - PhoneBox.Agent.Tests.dll (net10.0)
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining phonebox!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
