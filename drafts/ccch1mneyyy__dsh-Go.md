<!-- dark-draft: ccch1mneyyy/dsh-Go -->
<!-- draft-state: ready -->
# Upstream issue draft: ccch1mneyyy/dsh-Go

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/ccch1mneyyy/dsh-Go/issues/new
- **Stars:** 63594 · **Generated:** 2026-12-19T00:47:18.152Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: "iOS compile" workflow getting cancelled on main since 2026-12-17
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **iOS compile** workflow (`.github/workflows/ios-compile.yml`) on `main` has been getting cancelled since 2026-12-17. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/ccch1mneyyy/dsh-Go/actions/runs/50412430748 — dark (conclusion: `cancelled`), 2026-12-18 23:42 UTC
- Dark since: 2026-12-17 03:32 UTC (first run of the current streak)
- Job / step: `engine` → `Launch the real app`
- Likely cause: Canceling since a higher priority waiting request for ios-compile-refs/heads/main exists

<details><summary>End of the job log</summary>

```
Running Xcode build...
Xcode build done.                                           496.8s
✓ Built build/ios/iphonesimulator/Runner.app
##[notice]/9j/4AAQSkZJRgABAQAASABIAAD/4QBMRXhpZgAATU0AKgAAAAgAAYdpAAQAAAABAAAAGgAAAAAAA6ABAAMAAAABAAEAAKACAAQAAAABAAAAZaADAAQAAAABAAAA3AAAAAD/wAARCADcAGUDASIAAhEBAxEB/8QAHwAAAQUBAQEBAQEAAAAAAAAAAAECAwQFBgcICQoL/8QAtRAAA…
##[notice]0eSj7Zqn9+Spv7P1b0P/AH0P8aP7P1YHIU/99D/GlePkPUhN7qajJkcduaUXmqHpJJUh07VSMFSf+BD/ABpf7O1b+6f++h/jRePkGpCb3VB1kk4qP+0r/wD57NVr+ztWI2lTg/7Q/wAai/sjUP8Ann+o/wAad4+QtSL+0r//AJ7NV/TtSvGu0ilkLq5wQaq/2PqP/PL9R/jV7T9Ju…
getpwuid_r did not find a match for uid 501
##[notice]The real app is still running 30 seconds after launch.
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining dsh-Go!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
