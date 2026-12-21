<!-- dark-draft: beenuar/AiSOC -->
<!-- draft-state: ready -->
# Upstream issue draft: beenuar/AiSOC

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/beenuar/AiSOC/issues/new
- **Stars:** 9271 · **Generated:** 2026-12-21T12:40:06.397Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("Reproducible builds", "Chaos")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Reproducible builds (`.github/workflows/reproducible-builds.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/50720957370 — dark (conclusion: `failure`), 2026-12-21 03:24 UTC
- Dark since: 2026-12-21 03:24 UTC (first run of the current streak)
- Job / step: `slack-bot builds the same twice` → `Build slack-bot twice, from scratch each time`
- Likely cause: ERROR: failed to build: failed to solve: DeadlineExceeded: python:3.11-slim: failed to resolve source metadata for docker.io/library/python:3.11-slim: failed to do request: Head "https://registry-1.docker.io/v2/library/…

<details><summary>End of the job log</summary>

```
  17 |     # without re-locking remains a build error rather than a silent re-resolution
  18 |     # nobody reviewed.
  19 | >>> FROM python:3.11-slim AS deps
  20 |
  21 |     # `export` left poetry's core in 2.x, so the plugin that provides it is pinned
--------------------
ERROR: failed to build: failed to solve: DeadlineExceeded: python:3.11-slim: failed to resolve source metadata for docker.io/library/python:3.11-slim: failed to do request: Head "https://registry-1.docker.io/v2/library/…
##[error]Process completed with exit code 1.
```

</details>

### Chaos (`.github/workflows/chaos.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/50725608655 — dark (conclusion: `failure`), 2026-12-21 04:05 UTC
- Dark since: 2026-12-21 04:05 UTC (first run of the current streak)
- Job / step: `Store outages (live containers) (kafka, core, http://127.0.0.1:8081/readyz, ingest=http://127.0.0...` → `Bring the stack up`
- Likely cause: the stack did not come up; the outage below would grade nothing

<details><summary>End of the job log</summary>

```
 Container aisoc-qdrant Healthy
 Container aisoc-realtime Healthy
 Container aisoc-postgres Healthy
 Container aisoc-ingest Healthy
 Container aisoc-ollama Healthy
 Container aisoc-threatintel Healthy
container aisoc-ollama-pull exited (0)
##[error]the stack did not come up; the outage below would grade nothing
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining AiSOC!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
