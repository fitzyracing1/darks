<!-- dark-draft: 4lwayz/portwatch-vi -->
<!-- draft-state: ready -->
# Upstream issue draft: 4lwayz/portwatch-vi

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/4lwayz/portwatch-vi/issues/new
- **Stars:** 9144 · **Generated:** 2026-12-11T12:47:31.333Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Lab scoring" workflow failing on main since 2026-12-11
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Lab scoring** workflow (`.github/workflows/lab.yml`) on `main` has been failing since 2026-12-11. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/4lwayz/portwatch-vi/actions/runs/48775223477 — dark (conclusion: `failure`), 2026-12-11 11:40 UTC
- Dark since: 2026-12-11 11:40 UTC (first run of the current streak)
- Job / step: `levels` → `Send levels and points back to the Lab`
- Likely cause: Error: /admin/apply: HTTP 429

<details><summary>End of the job log</summary>

```
                     ^
Error: /admin/apply: HTTP 429
    at lab (file:///home/runner/work/portwatch-vi/portwatch-vi/scripts/lab-aggregate.mjs:39:22)
    at process.processTicksAndRejections (node:internal/process/task_queues:103:5)
    at async sendLevels (file:///home/runner/work/portwatch-vi/portwatch-vi/scripts/lab-aggregate.mjs:54:15)
    at async file:///home/runner/work/portwatch-vi/portwatch-vi/scripts/lab-aggregate.mjs:62:3
Node.js v22.23.5
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining portwatch-vi!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
