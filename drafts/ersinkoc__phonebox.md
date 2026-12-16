<!-- dark-draft: ersinkoc/phonebox -->
<!-- draft-state: ready -->
# Upstream issue draft: ersinkoc/phonebox

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/ersinkoc/phonebox/issues/new
- **Stars:** 17219 · **Generated:** 2026-12-16T18:33:46.139Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "build" workflow failing on main since 2026-12-16
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **build** workflow (`.github/workflows/build.yml`) on `main` has been failing since 2026-12-16. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/ersinkoc/phonebox/actions/runs/49851877165 — dark (conclusion: `failure`), 2026-12-16 16:53 UTC
- Dark since: 2026-12-16 16:53 UTC (first run of the current streak)
- Job / step: `Agent (win-x64)` → `Unit tests`
- Likely cause: Failed!  - Failed:     1, Passed:  7607, Skipped:     0, Total:  7608, Duration: 4 m 11 s - PhoneBox.Agent.Tests.dll (net10.0)

<details><summary>End of the job log</summary>

```
             ↓ (pos 0)
Collection: [PanelEvent { Seq = 1, Kind = notify, Data = {"title":"Read while off","text":"x","app":"App","source":"computer","key":"01894fb2-5550-4573-a697-93d0750fa11f","icon":null}, At = 1797440093672 }]
  Stack Trace:
     at ComputerNotificationsTests.ANotificationReadBeforeASettingsSaveIsNotSent() in D:\a\phonebox\phonebox\agent\PhoneBox.Agent.Tests\ComputerNotificationsTests.cs:line 301
   at ComputerNotificationsTests.ANotificationReadBeforeASettingsSaveIsNotSent() in D:\a\phonebox\phonebox\agent\PhoneBox.Agent.Tests\ComputerNotificationsTests.cs:line 303
--- End of stack trace from previous location ---
Failed!  - Failed:     1, Passed:  7607, Skipped:     0, Total:  7608, Duration: 4 m 11 s - PhoneBox.Agent.Tests.dll (net10.0)
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining phonebox!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
