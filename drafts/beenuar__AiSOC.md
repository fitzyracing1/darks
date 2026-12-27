<!-- dark-draft: beenuar/AiSOC -->
<!-- draft-state: ready -->
# Upstream issue draft: beenuar/AiSOC

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/beenuar/AiSOC/issues/new
- **Stars:** 9675 · **Generated:** 2026-12-27T06:41:00.095Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("Integration", "Grading integrity")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Integration (`.github/workflows/integration.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52056973387 — dark (conclusion: `failure`), 2026-12-27 04:29 UTC
- Dark since: 2026-12-27 04:29 UTC (first run of the current streak)
- Likely cause: step "The archive tier exports, verifies, rehydrates and ports (live ClickHouse + MinIO)" in job "Migrations (fresh apply, idempotent re-run, alembic round-trip)" exited nonzero

### Grading integrity (`.github/workflows/grading-integrity.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52061848460 — dark (conclusion: `failure`), 2026-12-27 05:18 UTC
- Dark since: 2026-12-27 05:18 UTC (first run of the current streak)
- Likely cause: step "Ask the Actions API what each required check actually executed" in job "No run on main passed without doing its work" exited nonzero

If this is already known or expected, feel free to close. Thanks for maintaining AiSOC!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
