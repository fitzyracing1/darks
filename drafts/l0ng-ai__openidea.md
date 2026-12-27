<!-- dark-draft: l0ng-ai/openidea -->
<!-- draft-state: ready -->
# Upstream issue draft: l0ng-ai/openidea

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/l0ng-ai/openidea/issues/new
- **Stars:** 17277 · **Generated:** 2026-12-27T06:41:00.095Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow getting cancelled on main since 2026-12-01
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been getting cancelled since 2026-12-01. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/l0ng-ai/openidea/actions/runs/52050893622 — dark (conclusion: `cancelled`), 2026-12-27 03:30 UTC
- Dark since: 2026-12-01 23:27 UTC (first run of the current streak)
- Job / step: `Rust (macos-latest)` → `Run cargo nextest run --workspace --no-fail-fast`
- Likely cause: The job has exceeded the maximum execution time of 1h15m0s

<details><summary>End of the job log</summary>

```
warning: `ide-host` (test "remote_env") generated 1 warning (1 duplicate)
warning: `ide-host` (test "language_smoke") generated 1 warning (1 duplicate)
warning: `ide-host` (test "android_env_overhead") generated 1 warning (1 duplicate)
warning: `ide-host` (test "terminal_activation") generated 1 warning (1 duplicate)
warning: `ide-host` (test "mobile_pairing") generated 1 warning (1 duplicate)
warning: `ide-host` (test "direnv") generated 1 warning (1 duplicate)
warning: `ide-host` (test "vcs_p4") generated 1 warning (1 duplicate)
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining openidea!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
