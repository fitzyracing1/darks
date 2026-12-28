<!-- dark-draft: beenuar/AiSOC -->
<!-- draft-state: ready -->
# Upstream issue draft: beenuar/AiSOC

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/beenuar/AiSOC/issues/new
- **Stars:** 9759 · **Generated:** 2026-12-28T18:38:22.469Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 10 workflows dark on main ("Publish Images", "Grading integrity", "SCIM (live)", +7 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Publish Images (`.github/workflows/publish-images.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52318371237 — dark (conclusion: `cancelled`), 2026-12-28 14:45 UTC
- Dark since: 2026-12-28 14:43 UTC (first run of the current streak)
- Job / step: `actions (amd64)`
- Likely cause: The run was canceled by @beenuar.

### Grading integrity (`.github/workflows/grading-integrity.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52328367181 — dark (conclusion: `failure`), 2026-12-28 15:40 UTC
- Dark since: 2026-12-28 14:43 UTC (first run of the current streak)
- Job / step: `No run on main ended cancelled` → `Ask the Actions API what actually ran`
- Likely cause: the cancellation is correct, record it in that gate's EXCEPTIONS with the

<details><summary>End of the job log</summary>

```
Find out why it was cancelled. If a concurrency group did it,
scripts/check_workflow_concurrency.py explains the shape and the fix. If
the cancellation is correct, record it in that gate's EXCEPTIONS with the
reason and what is lost.
Re-run it rather than excusing it, and do so now: the window above is the
whole of what this gate can see, so once the run ages out of it this
report goes green with nothing fixed.
##[error]Process completed with exit code 1.
```

</details>

### SCIM (live) (`.github/workflows/scim-live.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52318370521 — dark (conclusion: `cancelled`), 2026-12-28 14:45 UTC
- Dark since: 2026-12-28 14:43 UTC (first run of the current streak)
- Job / step: `SCIM provisions, lists and isolates through the real app`
- Likely cause: The run was canceled by @beenuar.

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52318371568 — dark (conclusion: `cancelled`), 2026-12-28 14:45 UTC
- Dark since: 2026-12-28 14:44 UTC (first run of the current streak)
- Job / step: `MCP — Type-check, Test & Build`
- Likely cause: The run was canceled by @beenuar.

### Integration (`.github/workflows/integration.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52318371399 — dark (conclusion: `cancelled`), 2026-12-28 14:45 UTC
- Dark since: 2026-12-28 14:44 UTC (first run of the current streak)
- Job / step: `What this change touches`
- Likely cause: The run was canceled by @beenuar.

### Action durability (live) (`.github/workflows/action-durability-live.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52318371515 — dark (conclusion: `cancelled`), 2026-12-28 14:45 UTC
- Dark since: 2026-12-28 14:44 UTC (first run of the current streak)
- Job / step: `One approval, one vendor call, or an honest unknown`
- Likely cause: The run was canceled by @beenuar.

### Lake tenant isolation (`.github/workflows/lake-isolation.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52318165960 — dark (conclusion: `cancelled`), 2026-12-28 14:44 UTC
- Dark since: 2026-12-28 14:44 UTC (first run of the current streak)
- Job / step: `rewriter (sqlglot >=30)`
- Likely cause: The run was canceled by @beenuar.

### Upgrade migration consistency (`.github/workflows/upgrade-migrations.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52318166704 — dark (conclusion: `cancelled`), 2026-12-28 14:44 UTC
- Dark since: 2026-12-28 14:44 UTC (first run of the current streak)
- Job / step: `Upgrade — image and schema consistency`
- Likely cause: The run was canceled by @beenuar.

### Check OpenAPI schema (`.github/workflows/check-openapi.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52318166653 — dark (conclusion: `cancelled`), 2026-12-28 14:44 UTC
- Dark since: 2026-12-28 14:44 UTC (first run of the current streak)
- Job / step: `Verify docs/openapi.yaml is up to date`
- Likely cause: The run was canceled by @beenuar.

### e2e (`.github/workflows/e2e.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52318264862 — dark (conclusion: `cancelled`), 2026-12-28 14:44 UTC
- Dark since: 2026-12-28 14:44 UTC (first run of the current streak)
- Job / step: `Buyer journey`
- Likely cause: The run was canceled by @beenuar.

If this is already known or expected, feel free to close. Thanks for maintaining AiSOC!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
