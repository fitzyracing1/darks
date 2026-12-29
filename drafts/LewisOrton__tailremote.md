<!-- dark-draft: LewisOrton/tailremote -->
<!-- draft-state: ready -->
# Upstream issue draft: LewisOrton/tailremote

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/LewisOrton/tailremote/issues/new
- **Stars:** 19421 · **Generated:** 2026-12-29T01:00:23.114Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI Checks" workflow failing on main since 2026-12-26
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI Checks** workflow (`.github/workflows/ci-checks.yml`) on `main` has been failing since 2026-12-26. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/LewisOrton/tailremote/actions/runs/52005078065 — dark (conclusion: `failure`), 2026-12-26 20:35 UTC
- Dark since: 2026-12-26 20:35 UTC (first run of the current streak)
- Job / step: `macOS HostHTTPServerTests` → `Run macOS HostHTTPServerTests`
- Likely cause: Executed 211 tests, with 1 failure (0 unexpected) in 30.904 (30.920) seconds

<details><summary>End of the job log</summary>

```
[HTTPTransferPacer Bench] Post-sessionEnded recovery 16MB: download=451.3 MB/s (0.035s)
[HTTPTransferPacer Stress] 6 concurrent streams (3 up + 3 down, 6MB total) with live congestion toggling: 23.50 MB/s (0.255s)
[HTTPTransferPacer 8-Stream Floor] 1024 KiB across 8 concurrent streams: 514.7 KiB/s (1.990s, cap=512 KiB/s)
◇ Test run started.
↳ Testing Library Version: 124.4
↳ Target Platform: arm64e-apple-macos14.0
✔ Test run with 0 tests passed after 0.001 seconds.
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining tailremote!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
