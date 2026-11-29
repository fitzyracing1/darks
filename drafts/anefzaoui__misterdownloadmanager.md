<!-- dark-draft: anefzaoui/misterdownloadmanager -->
<!-- draft-state: ready -->
# Upstream issue draft: anefzaoui/misterdownloadmanager

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anefzaoui/misterdownloadmanager/issues/new
- **Stars:** 19400 · **Generated:** 2026-11-29T12:39:53.262Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Android" workflow failing on main since 2026-11-29
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Android** workflow (`.github/workflows/android.yml`) on `main` has been failing since 2026-11-29. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/anefzaoui/misterdownloadmanager/actions/runs/46248110132 — dark (conclusion: `failure`), 2026-11-29 09:34 UTC
- Dark since: 2026-11-29 09:34 UTC (first run of the current streak)
- Job / step: `APKs and emulator` → `Emulator smoke test`
- Likely cause: The process '/usr/bin/sh' failed with exit code 1

<details><summary>End of the job log</summary>

```
TotalTime: 2521
WaitTime: 3069
Complete
== a download, then the app in the background
Starting: Intent { cmp=com.misterdownloadmanager.android.debug/com.misterdownloadmanager.android.MainActivity (has extras) }
Warning: Activity not started, intent has been delivered to currently running top-most instance.
FAIL: no notification for the download
##[error]The process '/usr/bin/sh' failed with exit code 1
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining misterdownloadmanager!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
