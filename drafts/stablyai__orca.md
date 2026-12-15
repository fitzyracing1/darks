<!-- dark-draft: stablyai/orca -->
<!-- draft-state: ready -->
# Upstream issue draft: stablyai/orca

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/stablyai/orca/issues/new
- **Stars:** 182940 · **Generated:** 2026-12-15T00:58:23.627Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Cloud Verify" workflow failing on main since 2026-12-14
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Cloud Verify** workflow (`.github/workflows/cloud-verify.yml`) on `main` has been failing since 2026-12-14. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/stablyai/orca/actions/runs/49421149013 — dark (conclusion: `failure`), 2026-12-14 23:37 UTC
- Dark since: 2026-12-14 23:37 UTC (first run of the current streak)
- Job / step: `test` → `Run pnpm test`
- Likely cause: × "pnpm recursive run" failed in /home/runner/work/orca/orca/cloud/apps/

<details><summary>End of the job log</summary>

```
apps/push test:
apps/push test: Failed
[ELIFECYCLE] Command failed with signal SIGTERM.
Error: ERR_PNPM_RECURSIVE_RUN_FIRST_FAIL
  × "pnpm recursive run" failed in /home/runner/work/orca/orca/cloud/apps/
  │ relay-edge
[ELIFECYCLE] Test failed. See above for more details.
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining orca!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
