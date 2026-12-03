<!-- dark-draft: t8y2/dbx -->
<!-- draft-state: ready -->
# Upstream issue draft: t8y2/dbx

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/t8y2/dbx/issues/new
- **Stars:** 32267 · **Generated:** 2026-12-03T07:01:36.520Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow failing on main since 2026-12-02
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-12-02. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/t8y2/dbx/actions/runs/47029531534 — dark (conclusion: `failure`), 2026-12-03 03:41 UTC
- Dark since: 2026-12-02 03:57 UTC (first run of the current streak)
- Job / step: `frontend-checks` → `Check frontend formatting`
- Likely cause: Finished in 18502ms on 4323 files using 4 threads.

<details><summary>End of the job log</summary>

```
> node scripts/sync-connection-types.mjs --check
Validated 89 connection type descriptors and 111 connection profiles.
Checking formatting...
apps/desktop/src/components/editor/AiAssistant.vue (1124ms)
apps/desktop/src/lib/ai/aiAttachments.ts (0ms)
Format issues found in above 2 files. Run without `--check` to fix.
Finished in 18502ms on 4323 files using 4 threads.
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining dbx!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
