<!-- dark-draft: anefzaoui/misterdownloadmanager -->
<!-- draft-state: ready -->
# Upstream issue draft: anefzaoui/misterdownloadmanager

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anefzaoui/misterdownloadmanager/issues/new
- **Stars:** 23243 · **Generated:** 2026-12-10T18:47:19.002Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Skipped: upstream already tracking

- Android (`.github/workflows/android.yml`): [issue #2743](https://github.com/anefzaoui/misterdownloadmanager/issues/2743) "💡 Ideas: Android", [issue #2736](https://github.com/anefzaoui/misterdownloadmanager/issues/2736) "🐞 Bugs: Android"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: 4 workflows dark on main ("User-Agent list", "CI", "CodeQL", +1 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### User-Agent list (`.github/workflows/user-agents.yml`)

- Latest run on `main`: https://github.com/anefzaoui/misterdownloadmanager/actions/runs/48488583787 — dark (conclusion: `failure`), 2026-12-10 06:35 UTC
- Dark since: 2026-12-10 06:35 UTC (first run of the current streak)
- Job / step: `probe (windows)` → `yt-dlp 2026.11.23 (yt-dlp_win.zip, checked)`
- Likely cause: D:\a\_temp\43b4c9ac-b12a-4a03-9065-17f8d94bd1d5.sh: line 13: unzip: command not found

<details><summary>End of the job log</summary>

```
(node:7728) [DEP0005] DeprecationWarning: Buffer() is deprecated due to security and usability issues. Please use the Buffer.alloc(), Buffer.allocUnsafe(), or Buffer.from() methods instead.
(Use `node --trace-deprecation ...` to show where the warning was created)
SHA256 digest of downloaded artifact is 9b0825cd1475948bec0174af3572d0383b8a7734d772dcfeb3616fab07f278e1
Artifact download completed successfully.
Total of 1 artifact(s) downloaded
Download artifact has finished successfully
D:\a\_temp\43b4c9ac-b12a-4a03-9065-17f8d94bd1d5.sh: line 13: unzip: command not found
##[error]Process completed with exit code 127.
```

</details>

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/anefzaoui/misterdownloadmanager/actions/runs/48611051873 — dark (conclusion: `cancelled`), 2026-12-10 18:00 UTC
- Dark since: 2026-12-10 17:59 UTC (first run of the current streak)
- Likely cause: run cancelled

### CodeQL (`.github/workflows/codeql.yml`)

- Latest run on `main`: https://github.com/anefzaoui/misterdownloadmanager/actions/runs/48611052207 — dark (conclusion: `cancelled`), 2026-12-10 18:00 UTC
- Dark since: 2026-12-10 18:00 UTC (first run of the current streak)
- Likely cause: run cancelled

### Docs (`.github/workflows/docs.yml`)

- Latest run on `main`: https://github.com/anefzaoui/misterdownloadmanager/actions/runs/48611052185 — dark (conclusion: `cancelled`), 2026-12-10 18:00 UTC
- Dark since: 2026-12-10 18:00 UTC (first run of the current streak)
- Likely cause: run cancelled

If this is already known or expected, feel free to close. Thanks for maintaining misterdownloadmanager!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
