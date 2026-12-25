<!-- dark-draft: anomalyco/opencode -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/opencode

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/opencode/issues/new
- **Stars:** 236270 · **Generated:** 2026-12-25T18:36:20.961Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: "Process daemon" workflow getting cancelled on dev since 2026-12-25
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Process daemon** workflow (`.github/workflows/check-process-daemon.yml`) on `dev` has been getting cancelled since 2026-12-25. Here is what I saw, in case it's useful:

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

If this is already known or expected, feel free to close. Thanks for maintaining opencode!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
