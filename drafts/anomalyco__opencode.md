<!-- dark-draft: anomalyco/opencode -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/opencode

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/opencode/issues/new
- **Stars:** 232703 · **Generated:** 2026-12-13T06:48:57.839Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "check-test" workflow failing on dev since 2026-12-13
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **check-test** workflow (`.github/workflows/check-test.yml`) on `dev` has been failing since 2026-12-13. Here is what I saw, in case it's useful:

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/49062502120 — dark (conclusion: `failure`), 2026-12-13 03:37 UTC
- Dark since: 2026-12-13 03:37 UTC (first run of the current streak)
- Job / step: `unit (linux)` → `Run unit tests`
- Likely cause: @opencode/tui#test: command (/home/runner/_work/opencode/opencode/packages/tui) /home/runner/.bun/bin/bun run test exited (1)

<details><summary>End of the job log</summary>

```
test/tool-subagent.test.ts:
test/browser-idle.test.ts:
test/sqlite-interrupt.test.ts:
test/database-migration.test.ts:
test/location-layer.test.ts:
test/instance-vanilla.test.ts:
error: script "test" exited with code 130
##[error]@opencode/tui#test: command (/home/runner/_work/opencode/opencode/packages/tui) /home/runner/.bun/bin/bun run test exited (1)
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining opencode!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
