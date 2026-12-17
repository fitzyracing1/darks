<!-- dark-draft: beenuar/AiSOC -->
<!-- draft-state: ready -->
# Upstream issue draft: beenuar/AiSOC

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/beenuar/AiSOC/issues/new
- **Stars:** 9062 · **Generated:** 2026-12-17T18:36:26.750Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 5 workflows dark on main ("Publish Images", "Grading integrity", "Security Audit", +2 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Publish Images (`.github/workflows/publish-images.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/50084670206 — dark (conclusion: `failure`), 2026-12-17 15:09 UTC
- Dark since: 2026-12-16 20:48 UTC (first run of the current streak)
- Likely cause: no cause found in annotations

### Grading integrity (`.github/workflows/grading-integrity.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/50084670869 — dark (conclusion: `failure`), 2026-12-17 15:09 UTC
- Dark since: 2026-12-16 20:48 UTC (first run of the current streak)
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

### Security Audit (`.github/workflows/security-audit.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/49901608763 — dark (conclusion: `failure`), 2026-12-16 20:50 UTC
- Dark since: 2026-12-16 20:48 UTC (first run of the current streak)
- Job / step: `security-audit` → `Enforce staged policy`
- Likely cause: High/critical dependency vulnerabilities found — see annotations above

<details><summary>End of the job log</summary>

```
+ @types/node 26.6.5
+ prettier 3.10.2
+ tsx 4.23.15
+ turbo 2.11.13
+ typescript 6.0.3
Done in 3.1s
Primary registry returned 403; retrying with https://registry.npmjs.org/
##[error]pnpm critical: GHSA-p4f5-76q4-ffq7 in vite
```

</details>

### Integration (`.github/workflows/integration.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/50084669772 — dark (conclusion: `failure`), 2026-12-17 15:09 UTC
- Dark since: 2026-12-16 20:49 UTC (first run of the current streak)
- Job / step: `Migrations (fresh apply, idempotent re-run, alembic round-trip)` → `BYOK gate rejects the former probe credential mismatch`
- Likely cause: AssertionError: probe credential guard changed; update the negative control

<details><summary>End of the job log</summary>

```
tests/test_sandbox_consent_live.py::test_enabling_uploads_records_who_agreed_to_which_text PASSED [ 33%]
tests/test_sandbox_consent_live.py::test_withdrawing_consent_clears_the_attribution PASSED [ 66%]
tests/test_sandbox_consent_live.py::test_the_provider_list_reflects_the_recorded_consent PASSED [100%]
============================== 3 passed in 0.83s ===============================
Traceback (most recent call last):
  File "<stdin>", line 5, in <module>
AssertionError: probe credential guard changed; update the negative control
##[error]Process completed with exit code 1.
```

</details>

### Image availability (`.github/workflows/image-availability.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/49994617320 — dark (conclusion: `failure`), 2026-12-17 06:44 UTC
- Dark since: 2026-12-17 06:44 UTC (first run of the current streak)
- Job / step: `Every image the deployment files name exists` → `Every reference resolves, at the version and the commit the tree is on`
- Likely cause: not resolved (published by somebody else): apache/kafka:3.9.1, clickhouse/clickhouse-server:23.8, confluentinc/cp-kafka:7.5.0, confluentinc/cp-zookeeper:7.5.0, ghcr.io/berriai/litellm:v1.102.1, grafana/grafana:10.2.0, g…

<details><summary>End of the job log</summary>

```
  present    ghcr.io/beenuar/aisoc-ingest:v12.0.0       apps/docs/docs/deployment/kubernetes.md (prose)  holds 12.0.0
  present    ghcr.io/beenuar/aisoc-enrichment:v12.0.0   apps/docs/docs/deployment/kubernetes.md (prose)  holds 12.0.0
  present    ghcr.io/beenuar/aisoc-web:v12.0.0          apps/docs/docs/deployment/kubernetes.md (prose)  holds 12.0.0
  present    ghcr.io/beenuar/aisoc-devcontainer:latest  apps/docs/docs/operations/codespaces.md (prose)  holds 24.4.0
  present    ghcr.io/beenuar/aisoc-ueba:latest          docs/decisions/0011-behavioural-baselines-in-core.md (prose)  holds 24.4.0
  present    ghcr.io/beenuar/aisoc-web:latest           docs/operations/publishing.md (prose)  holds 24.4.0
  not resolved (published by somebody else): apache/kafka:3.9.1, clickhouse/clickhouse-server:23.8, confluentinc/cp-kafka:7.5.0, confluentinc/cp-zookeeper:7.5.0, ghcr.io/berriai/litellm:v1.102.1, grafana/grafana:10.2.0,…
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining AiSOC!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
