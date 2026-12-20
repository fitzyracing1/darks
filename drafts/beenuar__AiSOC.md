<!-- dark-draft: beenuar/AiSOC -->
<!-- draft-state: ready -->
# Upstream issue draft: beenuar/AiSOC

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/beenuar/AiSOC/issues/new
- **Stars:** 9227 · **Generated:** 2026-12-20T12:37:03.294Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("Publish Images", "Image availability")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Publish Images (`.github/workflows/publish-images.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/50572607770 — dark (conclusion: `failure`), 2026-12-20 02:52 UTC
- Dark since: 2026-12-16 20:48 UTC (first run of the current streak)
- Job / step: `connectors (amd64)` → `Run docker/setup-buildx-action@37fe631027851001ddb9b187196cc803df7f5f0e`
- Likely cause: ERROR: received unexpected HTTP status: 502 Bad Gateway

<details><summary>End of the job log</summary>

```
#1 pulling image moby/buildkit:buildx-stable-1
#1 pulling image moby/buildkit:buildx-stable-1 4.9s done
#1 ERROR: received unexpected HTTP status: 502 Bad Gateway
------
 > [internal] booting buildkit:
------
ERROR: received unexpected HTTP status: 502 Bad Gateway
##[error]ERROR: received unexpected HTTP status: 502 Bad Gateway
```

</details>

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

If this is already known or expected, feel free to close. Thanks for maintaining AiSOC!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
