<!-- dark-draft: beenuar/AiSOC -->
<!-- draft-state: ready -->
# Upstream issue draft: beenuar/AiSOC

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/beenuar/AiSOC/issues/new
- **Stars:** 9263 · **Generated:** 2026-12-21T06:50:21.259Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("Image availability", "Reproducible builds", "Chaos")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Image availability (`.github/workflows/image-availability.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/50592655260 — dark (conclusion: `failure`), 2026-12-20 06:43 UTC
- Dark since: 2026-12-19 06:43 UTC (first run of the current streak)
- Job / step: `Every image the deployment files name exists` → `Every reference resolves, at the version and the commit the tree is on`
- Likely cause: not resolved (published by somebody else): apache/kafka:3.9.1, clickhouse/clickhouse-server:23.8, confluentinc/cp-kafka:7.5.0, confluentinc/cp-zookeeper:7.5.0, ghcr.io/berriai/litellm:v1.102.1, grafana/grafana:10.2.0, g…

<details><summary>End of the job log</summary>

```
  present    ghcr.io/beenuar/aisoc-ingest:v12.0.0       apps/docs/docs/deployment/kubernetes.md (prose)  holds 12.0.0
  present    ghcr.io/beenuar/aisoc-enrichment:v12.0.0   apps/docs/docs/deployment/kubernetes.md (prose)  holds 12.0.0
  present    ghcr.io/beenuar/aisoc-web:v12.0.0          apps/docs/docs/deployment/kubernetes.md (prose)  holds 12.0.0
  present    ghcr.io/beenuar/aisoc-devcontainer:latest  apps/docs/docs/operations/codespaces.md (prose)  holds 24.4.0
  present    ghcr.io/beenuar/aisoc-ueba:latest          docs/decisions/0011-behavioural-baselines-in-core.md (prose)  holds 24.5.0
  present    ghcr.io/beenuar/aisoc-web:latest           docs/operations/publishing.md (prose)  holds 24.5.0
  not resolved (published by somebody else): apache/kafka:3.9.1, clickhouse/clickhouse-server:23.8, confluentinc/cp-kafka:7.5.0, confluentinc/cp-zookeeper:7.5.0, ghcr.io/berriai/litellm:v1.102.1, grafana/grafana:10.2.0,…
##[error]Process completed with exit code 1.
```

</details>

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
