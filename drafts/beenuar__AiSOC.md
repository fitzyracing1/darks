<!-- dark-draft: beenuar/AiSOC -->
<!-- draft-state: ready -->
# Upstream issue draft: beenuar/AiSOC

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/beenuar/AiSOC/issues/new
- **Stars:** 9059 · **Generated:** 2026-12-17T12:38:58.365Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 8 workflows dark on main ("Publish Images", "Grading integrity", "Security Audit", +5 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Publish Images (`.github/workflows/publish-images.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/49901608645 — dark (conclusion: `failure`), 2026-12-16 20:50 UTC
- Dark since: 2026-12-16 20:48 UTC (first run of the current streak)
- Job / step: `threatintel (amd64)` → `Run docker/setup-buildx-action@37fe631027851001ddb9b187196cc803df7f5f0e`
- Likely cause: ERROR: Error response from daemon: Head "https://registry-1.docker.io/v2/moby/buildkit/manifests/buildx-stable-1": unauthorized: incorrect username or password

<details><summary>End of the job log</summary>

```
#1 [internal] booting buildkit
#1 pulling image moby/buildkit:buildx-stable-1 0.1s done
#1 ERROR: Error response from daemon: Head "https://registry-1.docker.io/v2/moby/buildkit/manifests/buildx-stable-1": unauthorized: incorrect username or password
------
 > [internal] booting buildkit:
------
ERROR: Error response from daemon: Head "https://registry-1.docker.io/v2/moby/buildkit/manifests/buildx-stable-1": unauthorized: incorrect username or password
##[error]ERROR: Error response from daemon: Head "https://registry-1.docker.io/v2/moby/buildkit/manifests/buildx-stable-1": unauthorized: incorrect username or password
```

</details>

### Grading integrity (`.github/workflows/grading-integrity.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/49982588580 — dark (conclusion: `failure`), 2026-12-17 05:18 UTC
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

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/49901608795 — dark (conclusion: `failure`), 2026-12-16 20:50 UTC
- Dark since: 2026-12-16 20:49 UTC (first run of the current streak)
- Job / step: `Python — Lint & Type-check` → `The type-check this job is named after`
- Likely cause: check_mypy_baseline: FAIL

<details><summary>End of the job log</summary>

```
  services/threatintel: 1 finding(s) across 1 file(s)
  services/ueba: 3 finding(s) across 3 file(s)
  (unmanaged): 33 finding(s) across 15 file(s)
  943 finding(s) total, 21 tree(s) + (unmanaged) checked: packages/aisoc-ai-sdk, packages/aisoc-benchmark, packages/aisoc-cli, packages/aisoc-detections, packages/aisoc-sandbox, packages/plugin-sdk-py, packages/sdk-py, …
check_mypy_baseline: FAIL
  - (unmanaged)/tests/test_connector_types_generated.py: 2 `arg-type` finding(s), baseline records 0 (findings -> baseline). Fix it, or if it is genuinely correct add a targeted `# type: ignore[arg-type]` with a comment…
  - packages/aisoc-sandbox/tests/test_honesty.py: 1 `no-any-return` finding(s), baseline records 0 (findings -> baseline). Fix it, or if it is genuinely correct add a targeted `# type: ignore[no-any-return]` with a comm…
##[error]Process completed with exit code 1.
```

</details>

### Integration (`.github/workflows/integration.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/49901608593 — dark (conclusion: `failure`), 2026-12-16 20:50 UTC
- Dark since: 2026-12-16 20:49 UTC (first run of the current streak)
- Job / step: `Migrations (fresh apply, idempotent re-run, alembic round-trip)` → `BYOK gate rejects the former probe credential mismatch`
- Likely cause: AssertionError: probe credential guard changed; update the negative control

<details><summary>End of the job log</summary>

```
tests/test_sandbox_consent_live.py::test_enabling_uploads_records_who_agreed_to_which_text PASSED [ 33%]
tests/test_sandbox_consent_live.py::test_withdrawing_consent_clears_the_attribution PASSED [ 66%]
tests/test_sandbox_consent_live.py::test_the_provider_list_reflects_the_recorded_consent PASSED [100%]
============================== 3 passed in 0.86s ===============================
Traceback (most recent call last):
  File "<stdin>", line 5, in <module>
AssertionError: probe credential guard changed; update the negative control
##[error]Process completed with exit code 1.
```

</details>

### CodeQL (`.github/workflows/codeql.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/49901608450 — dark (conclusion: `failure`), 2026-12-16 20:50 UTC
- Dark since: 2026-12-16 20:49 UTC (first run of the current streak)
- Job / step: `Analyze (python)` → `Perform CodeQL Analysis`
- Likely cause: API rate limit exceeded for installation. If you reach out to GitHub Support for help, please include the request ID D02D:18FFD6:34DE8:507E9:6B231304 and timestamp 2026-12-16 22:39:00 UTC. For more on scraping GitHub and how it may affect y

<details><summary>End of the job log</summary>

```
Processed diagnostic messages (removed 0 due to limits, created 0 summary diagnostics for status page).
Interpreted diagnostic messages (35ms).
Exporting results to SARIF...
Exported results to SARIF (374ms).
CodeQL scanned 105 out of 105 GitHub Actions files and 2865 out of 2865 Python files in this invocation. Check the status page for overall coverage information: https://github.com/beenuar/AiSOC/security/code-scanning/to…
Post-processing sarif files: ["/home/runner/work/AiSOC/results/python.sarif"]
Adding fingerprints to SARIF file. See https://docs.github.com/en/code-security/reference/code-scanning/sarif-support-for-code-scanning#data-for-preventing-duplicated-alerts for more information.
##[error]API rate limit exceeded for installation. If you reach out to GitHub Support for help, please include the request ID D02D:18FFD6:34DE8:507E9:6B231304 and timestamp 2026-12-16 22:39:00 UTC. For more on scraping …
```

</details>

### OpenSSF Scorecard (`.github/workflows/scorecard.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/49901608495 — dark (conclusion: `cancelled`), 2026-12-16 20:50 UTC
- Dark since: 2026-12-16 20:50 UTC (first run of the current streak)
- Job / step: `Scorecard analysis` → `Run analysis`
- Likely cause: The job has exceeded the maximum execution time of 15m0s

<details><summary>End of the job log</summary>

```
  Event file: /github/workflow/event.json
  Event name: push
  Fork repository: false
  Private repository: false
  Publication enabled: true
  Default branch: main
time="2026-12-16T22:32:50Z" level=info msg="Rate limit exceeded. Waiting 18m5.027756311s to retry..."
##[error]The operation was canceled.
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
