<!-- dark-draft: oraios/serena -->
<!-- draft-state: ready -->
# Upstream issue draft: oraios/serena

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/oraios/serena/issues/new
- **Stars:** 32230 · **Generated:** 2026-12-14T18:42:08.876Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Tests" workflow failing on main since 2026-12-14
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Tests** workflow (`.github/workflows/pytest.yml`) on `main` has been failing since 2026-12-14. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/oraios/serena/actions/runs/49309276525 — dark (conclusion: `failure`), 2026-12-14 14:28 UTC
- Dark since: 2026-12-14 14:28 UTC (first run of the current streak)
- Job / step: `jvm (ubuntu-24.04)` → `Test with pytest`
- Likely cause: ==== 1 failed, 186 passed, 28 skipped, 2697 deselected in 222.08s (0:03:42) ====

<details><summary>End of the job log</summary>

```
INFO     solidlsp.ls_process:ls_process.py:631 Language server stdout reader thread has terminated
INFO     solidlsp.util.subprocess_util:subprocess_util.py:510 LS[csharp] terminated successfully with exit code -15.
=========================== short test summary info ============================
FAILED test/serena/test_ls_file_sync.py::test_new_csharp_file_is_folded_into_compilation - AssertionError: new file was analyzed as a standalone document instead of being folded into the already-loaded project (phantom …
assert not True
 +  where True = any(<generator object test_new_csharp_file_is_folded_into_compilation.<locals>.<genexpr> at 0x7efff5332180>)
==== 1 failed, 186 passed, 28 skipped, 2697 deselected in 222.08s (0:03:42) ====
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining serena!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
