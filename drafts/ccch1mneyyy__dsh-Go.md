<!-- dark-draft: ccch1mneyyy/dsh-Go -->
<!-- draft-state: ready -->
# Upstream issue draft: ccch1mneyyy/dsh-Go

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/ccch1mneyyy/dsh-Go/issues/new
- **Stars:** 37357 · **Generated:** 2026-12-03T12:53:43.056Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: "iOS compile" workflow getting cancelled on main since 2026-11-30
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **iOS compile** workflow (`.github/workflows/ios-compile.yml`) on `main` has been getting cancelled since 2026-11-30. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/ccch1mneyyy/dsh-Go/actions/runs/47102448715 — dark (conclusion: `cancelled`), 2026-12-03 12:07 UTC
- Dark since: 2026-11-30 06:44 UTC (first run of the current streak)
- Job / step: `engine` → `Drive other apps with the phone runner`
- Likely cause: Canceling since a higher priority waiting request for ios-compile-refs/heads/main exists

<details><summary>End of the job log</summary>

```
##[notice]/9j/4AAQSkZJRgABAQAASABIAAD/4QBMRXhpZgAATU0AKgAAAAgAAYdpAAQAAAABAAAAGgAAAAAAA6ABAAMAAAABAAEAAKACAAQAAAABAAAAZaADAAQAAAABAAAA3AAAAAD/wAARCADcAGUDASIAAhEBAxEB/8QAHwAAAQUBAQEBAQEAAAAAAAAAAAECAwQFBgcICQoL/8QAtRAAA…
##[notice]pvkQ4K7Bg0vkQnqg4GKAJBtYZXB+lOwKRVVRtUYFOoAKKKKAP//U7ilpKWrAKKKKAFpaSloAKWkpaQBRRRQAtLSUtABRRRQB/9k=
getpwuid_r did not find a match for uid 501
##[notice]The real app is still running 30 seconds after launch.
##[notice]Thread_189746   DispatchQueue_1: com.apple.main-thread  (serial): mach_msg2_trap  (in libsystem_kernel.dylib) < mach_msg2_internal  (in libsystem_kernel.dylib) < mach_msg_overwrite  (in libsystem_kernel.dylib)…
Thread_190008: __workq_kernreturn  (in libsystem_kernel.dylib) < _pthread_wqthread  (in libsystem_pthread.dylib) < start_wqthread  (in libsystem_pthread.dylib)
Thread_190076: com.apple.uikit.eventfetch-thread: mach_msg2_trap  (in libsystem_kernel.dylib) < mach_msg2_internal  (in libsystem_kernel.dylib) < mach_msg_overwrite  (in libsystem_kernel.dylib) < mach_msg  (in libsystem…
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining dsh-Go!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
