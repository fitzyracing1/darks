<!-- dark-draft: ly05010419/MacNativeGames -->
<!-- draft-state: ready -->
# Upstream issue draft: ly05010419/MacNativeGames

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/ly05010419/MacNativeGames/issues/new
- **Stars:** 8567 · **Generated:** 2026-12-07T12:45:08.988Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Source regressions" workflow failing on main since 2026-12-07
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Source regressions** workflow (`.github/workflows/tests.yml`) on `main` has been failing since 2026-12-07. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/ly05010419/MacNativeGames/actions/runs/47811267123 — dark (conclusion: `failure`), 2026-12-07 11:33 UTC
- Dark since: 2026-12-07 11:20 UTC (first run of the current streak)
- Job / step: `Source tests (core)` → `Run synthetic container, update and native path tests`
- Likely cause: FAILED (failures=1, skipped=59, expected failures=1)

<details><summary>End of the job log</summary>

```
+ fbe13ec8ce482d92f94015f68eaa62af4417536d35ff190b2bad4397f8a4113f
----------------------------------------------------------------------
Ran 89 tests in 28.702s
FAILED (failures=1)
----------------------------------------------------------------------
Ran 3124 tests in 813.368s
FAILED (failures=1, skipped=59, expected failures=1)
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining MacNativeGames!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
