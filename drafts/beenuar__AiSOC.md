<!-- dark-draft: beenuar/AiSOC -->
<!-- draft-state: ready -->
# Upstream issue draft: beenuar/AiSOC

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/beenuar/AiSOC/issues/new
- **Stars:** 9979 · **Generated:** 2026-12-14T07:03:35.058Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Chaos" workflow failing on main since 2026-12-14
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Chaos** workflow (`.github/workflows/chaos.yml`) on `main` has been failing since 2026-12-14. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/49210081672 — dark (conclusion: `failure`), 2026-12-14 04:07 UTC
- Dark since: 2026-12-14 04:07 UTC (first run of the current streak)
- Job / step: `Store outages (live containers) (clickhouse, full, http://127.0.0.1:8003/readyz, fusion=http://12...` → `Bring the stack up`
- Likely cause: the stack did not come up; the outage below would grade nothing

<details><summary>End of the job log</summary>

```
 Container aisoc-actions Healthy
 Container aisoc-clickhouse Healthy
 Container aisoc-opensearch Healthy
 Container aisoc-redis Healthy
 Container aisoc-threatintel Healthy
 Container aisoc-litellm Healthy
container aisoc-ollama-pull exited (0)
##[error]the stack did not come up; the outage below would grade nothing
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining AiSOC!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
