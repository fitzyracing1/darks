<!-- dark-draft: walidboulanouar/freefall -->
<!-- draft-state: ready -->
# Upstream issue draft: walidboulanouar/freefall

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/walidboulanouar/freefall/issues/new
- **Stars:** 23028 · **Generated:** 2026-12-17T12:38:58.365Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow failing on main since 2026-12-17
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-12-17. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/walidboulanouar/freefall/actions/runs/49992238722 — dark (conclusion: `failure`), 2026-12-17 06:28 UTC
- Dark since: 2026-12-17 06:28 UTC (first run of the current streak)
- Job / step: `python-windows` → `Tests (Windows)`
- Likely cause: 8 failed, 4947 passed, 116 skipped in 553.17s (0:09:13)

<details><summary>End of the job log</summary>

```
FAILED tests/test_live_burst.py::test_resolver_retries_when_a_changed_frame_arrives - AssertionError: assert 1 == 2
 +  where 1 = <AsyncMock id='1700911753808'>.await_count
FAILED tests/test_msi_paths.py::test_msi_uses_literal_checkout_paths[plain] - subprocess.CalledProcessError: Command '['C:\\Program Files\\PowerShell\\7\\pwsh.EXE', '-NoProfile', '-NonInteractive', '-Command', "\n    $E…
FAILED tests/test_msi_paths.py::test_msi_uses_literal_checkout_paths[build[2026]] - subprocess.CalledProcessError: Command '['C:\\Program Files\\PowerShell\\7\\pwsh.EXE', '-NoProfile', '-NonInteractive', '-Command', "\n…
FAILED tests/test_msi_rustflags.py::test_msi_restores_rustflags[success-None] - subprocess.CalledProcessError: Command '['C:\\Program Files\\PowerShell\\7\\pwsh.EXE', '-NoProfile', '-NonInteractive', '-Command', "\n    …
FAILED tests/test_msi_rustflags.py::test_msi_restores_rustflags[success--C debuginfo=2] - subprocess.CalledProcessError: Command '['C:\\Program Files\\PowerShell\\7\\pwsh.EXE', '-NoProfile', '-NonInteractive', '-Command…
8 failed, 4947 passed, 116 skipped in 553.17s (0:09:13)
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining freefall!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
