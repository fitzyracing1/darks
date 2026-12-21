<!-- dark-draft: oraios/serena -->
<!-- draft-state: ready -->
# Upstream issue draft: oraios/serena

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/oraios/serena/issues/new
- **Stars:** 32421 · **Generated:** 2026-12-21T12:40:06.397Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Tests" workflow failing on main since 2026-12-14
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Tests** workflow (`.github/workflows/pytest.yml`) on `main` has been failing since 2026-12-14. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/oraios/serena/actions/runs/49399743399 — dark (conclusion: `failure`), 2026-12-14 21:40 UTC
- Dark since: 2026-12-14 14:28 UTC (first run of the current streak)
- Job / step: `other-langs (ubuntu-24.04)` → `Test with pytest`
- Likely cause: = 398 passed, 83 skipped, 2413 deselected, 1 xpassed, 24 errors in 258.36s (0:04:18) =

<details><summary>End of the job log</summary>

```
2. Install the AL extension in VS Code (ms-dynamics-smb.al)
3. Ensure internet connection for automatic download
ERROR test/solidlsp/al/test_al_basic.py::TestALPathNormalization::test_bare_symbol_names[al] - RuntimeError: Failed to locate or download AL Language Server. Please either:
1. Set AL_EXTENSION_PATH environment variable to the AL extension directory
2. Install the AL extension in VS Code (ms-dynamics-smb.al)
3. Ensure internet connection for automatic download
= 398 passed, 83 skipped, 2413 deselected, 1 xpassed, 24 errors in 258.36s (0:04:18) =
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining serena!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
