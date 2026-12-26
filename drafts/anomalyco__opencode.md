<!-- dark-draft: anomalyco/opencode -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/opencode

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/opencode/issues/new
- **Stars:** 236343 · **Generated:** 2026-12-26T00:48:44.983Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on dev ("Process daemon", "check-test")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### Process daemon (`.github/workflows/check-process-daemon.yml`)

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/51774797498 — dark (conclusion: `cancelled`), 2026-12-25 11:03 UTC
- Dark since: 2026-12-25 11:03 UTC (first run of the current streak)
- Job / step: `Windows (arm64)` → `Check Clippy`
- Likely cause: The job has exceeded the maximum execution time of 45m0s

<details><summary>End of the job log</summary>

```
Received 401969128 of 401969128 (100.0%), 66.2 MBs/sec
Cache Size: ~383 MB (401969128 B)
[command]"C:\Program Files\Git\usr\bin\tar.exe" -xf D:/a/_temp/24ec2806-d4cb-4e5e-a64b-908c14351e13/cache.tzst -P -C D:/a/opencode/opencode --force-local --use-compress-program "zstd -d"
Cache restored successfully
Restored from cache key "v0-rust-windows-aarch64-pc-windows-msvc-zig-0.16.0-windows-Windows_NT-arm64-fe474dc7-2ff89abc" full match: true.
    Updating crates.io index
   Compiling opencode-pty v0.6.1 (D:\a\opencode\opencode\packages\process-daemon)
##[error]The operation was canceled.
```

</details>

### check-test (`.github/workflows/check-test.yml`)

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/51870295243 — dark (conclusion: `failure`), 2026-12-26 00:22 UTC
- Dark since: 2026-12-26 00:22 UTC (first run of the current streak)
- Job / step: `unit (windows)` → `Run unit tests`
- Likely cause: @opencode/core#test: command (C:\runner\_work\opencode\opencode\packages\core) C:\Users\runneradmin\.bun\bin\bun.exe run test exited (1)

<details><summary>End of the job log</summary>

```
  durationMs: 0,
}
[00:27:00.498] INFO (#670080): database migration started {
  migration: "deferred-dangling",
}
[00:27:00.498] ERROR (#670080): database migration failed {
  migration: "deferred-dangling",
##[error]@opencode/core#test: command (C:\runner\_work\opencode\opencode\packages\core) C:\Users\runneradmin\.bun\bin\bun.exe run test exited (1)
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining opencode!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
