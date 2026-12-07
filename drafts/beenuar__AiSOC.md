<!-- dark-draft: beenuar/AiSOC -->
<!-- draft-state: ready -->
# Upstream issue draft: beenuar/AiSOC

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/beenuar/AiSOC/issues/new
- **Stars:** 9639 · **Generated:** 2026-12-07T18:41:48.851Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("CodeQL alert gate", "Chaos")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CodeQL alert gate (`.github/workflows/codeql-alert-gate.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/47875805694 — dark (conclusion: `failure`), 2026-12-07 17:11 UTC
- Dark since: 2026-12-07 14:14 UTC (first run of the current streak)
- Job / step: `Zero open CodeQL alerts` → `Gate — main`
- Likely cause: FAIL — 3 finding(s):

<details><summary>End of the job log</summary>

```
  analysed       python                   2026-12-07T17:23:07+00:00  (0d ago)
open CodeQL alerts   3 (every severity, `note` included)
dismissed        59 — audited accepted risk, not gated here
FAIL — 3 finding(s):
  [open-alert] #1207 py/import-and-import-from [note] services/agents/tests/test_router_context_bundle.py:104
  [open-alert] #1206 py/unused-local-variable [note] services/agents/tests/test_router_context_bundle.py:139
  [open-alert] #1205 py/unused-local-variable [note] services/agents/tests/test_router_context_bundle.py:139
##[error]Process completed with exit code 1.
```

</details>

### Chaos (`.github/workflows/chaos.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/47843329472 — dark (conclusion: `failure`), 2026-12-07 14:33 UTC
- Dark since: 2026-12-07 14:33 UTC (first run of the current streak)
- Job / step: `Store outages (live containers) (clickhouse, full, http://127.0.0.1:8003/readyz, fusion=http://12...` → `Bring the stack up`
- Likely cause: the stack did not come up; the outage below would grade nothing

<details><summary>End of the job log</summary>

```
 Container aisoc-opensearch Healthy
 Container aisoc-realtime Healthy
 Container aisoc-neo4j Healthy
 Container aisoc-qdrant Healthy
 Container aisoc-postgres Healthy
 Container aisoc-connectors Healthy
container aisoc-ollama-pull exited (0)
##[error]the stack did not come up; the outage below would grade nothing
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining AiSOC!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
