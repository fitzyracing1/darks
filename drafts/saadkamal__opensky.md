<!-- dark-draft: saadkamal/opensky -->
<!-- draft-state: ready -->
# Upstream issue draft: saadkamal/opensky

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/saadkamal/opensky/issues/new
- **Stars:** 8874 · **Generated:** 2026-12-27T00:52:20.466Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow getting cancelled on main since 2026-12-27
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been getting cancelled since 2026-12-27. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/saadkamal/opensky/actions/runs/52031449425 — dark (conclusion: `cancelled`), 2026-12-27 00:27 UTC
- Dark since: 2026-12-27 00:27 UTC (first run of the current streak)
- Job / step: `Desktop · windows-latest` → `Package and inspect application`
- Likely cause: Canceling since a higher priority waiting request for ci-CI-refs/heads/main exists

<details><summary>End of the job log</summary>

```
  Building Custom Rule C:/Users/RUNNER~1/AppData/Local/Temp/opensky-build-gp8ngG/source/src/CMakeLists.txt
  whisper.cpp
  whisper-aneforge.cpp
  Generating Code...
  whisper.vcxproj -> C:\Users\runneradmin\AppData\Local\Temp\opensky-build-gp8ngG\whisper-server-compat.exe\src\Release\whisper.lib
  Building Custom Rule C:/Users/RUNNER~1/AppData/Local/Temp/opensky-build-gp8ngG/source/examples/CMakeLists.txt
  common.cpp
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining opensky!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
