<!-- dark-draft: eslint/eslint -->
<!-- draft-state: ready -->
# Upstream issue draft: eslint/eslint

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/eslint/eslint/issues/new
- **Stars:** 27672 · **Generated:** 2026-12-03T12:53:43.056Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Data Fetch" workflow failing on main since 2026-12-03
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Data Fetch** workflow (`.github/workflows/update-readme.yml`) on `main` has been failing since 2026-12-03. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/eslint/eslint/actions/runs/47065212717 — dark (conclusion: `failure`), 2026-12-03 08:17 UTC
- Dark since: 2026-12-03 08:17 UTC (first run of the current streak)
- Job / step: `build` → `Update README with latest team and sponsor data`
- Likely cause: Error: Failed to fetch team data: 404

<details><summary>End of the job log</summary>

```
		      ^
Error: Failed to fetch team data: 404
    at fetchTeamData (/home/runner/work/eslint/eslint/tools/update-readme.js:58:9)
    at process.processTicksAndRejections (node:internal/process/task_queues:104:5)
    at async Promise.all (index 1)
    at async /home/runner/work/eslint/eslint/tools/update-readme.js:129:30
Node.js v26.13.1
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining eslint!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
