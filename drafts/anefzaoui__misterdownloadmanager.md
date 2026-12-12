<!-- dark-draft: anefzaoui/misterdownloadmanager -->
<!-- draft-state: ready -->
# Upstream issue draft: anefzaoui/misterdownloadmanager

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anefzaoui/misterdownloadmanager/issues/new
- **Stars:** 23544 · **Generated:** 2026-12-12T00:59:08.209Z
- Nothing in this file has been sent anywhere.

## Skipped: upstream already tracking

- Android (`.github/workflows/android.yml`): [issue #2743](https://github.com/anefzaoui/misterdownloadmanager/issues/2743) "💡 Ideas: Android", [issue #2736](https://github.com/anefzaoui/misterdownloadmanager/issues/2736) "🐞 Bugs: Android"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: "User-Agent list" workflow failing on main since 2026-12-10
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **User-Agent list** workflow (`.github/workflows/user-agents.yml`) on `main` has been failing since 2026-12-10. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/anefzaoui/misterdownloadmanager/actions/runs/48729477293 — dark (conclusion: `failure`), 2026-12-11 06:35 UTC
- Dark since: 2026-12-10 06:35 UTC (first run of the current streak)
- Job / step: `probe (windows)` → `yt-dlp 2026.11.23 (yt-dlp_win.zip, checked)`
- Likely cause: D:\a\_temp\e1ba6abf-35dd-4667-8aee-326a0b5c58db.sh: line 13: unzip: command not found

<details><summary>End of the job log</summary>

```
(node:7564) [DEP0005] DeprecationWarning: Buffer() is deprecated due to security and usability issues. Please use the Buffer.alloc(), Buffer.allocUnsafe(), or Buffer.from() methods instead.
(Use `node --trace-deprecation ...` to show where the warning was created)
SHA256 digest of downloaded artifact is 5ab4ce8a47ccbfab70c1fd6a1dcbe41aca6b4c58926e23a82e0cbd83b50a6d0e
Artifact download completed successfully.
Total of 1 artifact(s) downloaded
Download artifact has finished successfully
D:\a\_temp\e1ba6abf-35dd-4667-8aee-326a0b5c58db.sh: line 13: unzip: command not found
##[error]Process completed with exit code 127.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining misterdownloadmanager!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
