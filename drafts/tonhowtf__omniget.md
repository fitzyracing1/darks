<!-- dark-draft: tonhowtf/omniget -->
<!-- draft-state: ready -->
# Upstream issue draft: tonhowtf/omniget

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/tonhowtf/omniget/issues/new
- **Stars:** 14867 · **Generated:** 2026-12-07T06:57:43.839Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "dead-code" workflow failing on main since 2026-11-23
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **dead-code** workflow (`.github/workflows/dead-code.yml`) on `main` has been failing since 2026-11-23. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/tonhowtf/omniget/actions/runs/46389243390 — dark (conclusion: `failure`), 2026-11-30 09:18 UTC
- Dark since: 2026-11-23 09:17 UTC (first run of the current streak)
- Job / step: `scan` → `Unused files and dependencies (knip)`
- Likely cause: src/lib/icons/errors.test.ts

<details><summary>End of the job log</summary>

```
src/lib/superpowers/pins.test.ts
src/lib/superpowers/search.test.ts
src/lib/test-dom.ts
src/lib/transfer/helpers.test.ts
src/lib/tube/dash.test.ts
src/routes/(windows)/_kitchen-sink/page.test.ts
 ELIFECYCLE  Command failed with exit code 2.
##[error]Process completed with exit code 2.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining omniget!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
