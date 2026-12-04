<!-- dark-draft: triggerdotdev/trigger.dev -->
<!-- draft-state: ready -->
# Upstream issue draft: triggerdotdev/trigger.dev

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/triggerdotdev/trigger.dev/issues/new
- **Stars:** 16869 · **Generated:** 2026-12-04T01:34:28.574Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("🛡️ E2E Tests: Webapp Auth (full)", "🗺️ Observability Map", "🚀 Publish Trigger.dev Docker")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### 🛡️ E2E Tests: Webapp Auth (full) (`.github/workflows/e2e-webapp-auth-full.yml`)

- Latest run on `main`: https://github.com/triggerdotdev/trigger.dev/actions/runs/47032006560 — dark (conclusion: `failure`), 2026-12-03 04:00 UTC
- Dark since: 2026-11-28 04:00 UTC (first run of the current streak)
- Job / step: `🛡️ E2E Auth Tests (full)` → `🛡️ Run Webapp Full Auth E2E Tests`
- Likely cause: {"traceId":"9927f6f6602254f3e09d1a3310c39520","parentId":"44dce19c85c7cf5c","message":"enqueue","spanId":"2ebb47b7f648eeae","kind":3,"timestamp":1796270599745000,"duration":4404.07,"attributes":{"job_type":"expireRun","…

<details><summary>End of the job log</summary>

```
{"traceId":"271039d56e27b2d8e57f3158b257e672","message":"api_auth.tenant_usage","spanId":"e8dddeda251ed7e5","kind":0,"timestamp":1796270602414000,"duration":6.392,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"cfcce4d73be9e879ac15c4b05b8c1f98","message":"api_auth.tenant_usage","spanId":"6ccfda77c8ee3a2c","kind":0,"timestamp":1796270602414000,"duration":6.522,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"d4c0b376242d89faab21c8b75f29b7a0","message":"api_auth.tenant_usage","spanId":"6235552b0dc8ec68","kind":0,"timestamp":1796270602414000,"duration":6.242,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"874d845f695bb4965692bf7146df22f2","message":"api_auth.tenant_usage","spanId":"0dfac9f3a57cfdef","kind":0,"timestamp":1796270602414000,"duration":6.683,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"5e9a6d20b55c32dbcb2e8a414acbe669","message":"api_auth.tenant_usage","spanId":"48a2d2b186608710","kind":0,"timestamp":1796270602415000,"duration":7.685,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"c65ef7072537c3e629320394c5873f93","message":"api_auth.tenant_usage","spanId":"55d663a810173e1e","kind":0,"timestamp":1796270602415000,"duration":6.532,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"491cf53a474ca3cf5d2e66a649b236a7","message":"api_auth.tenant_usage","spanId":"3df309a2e9afd023","kind":0,"timestamp":1796270602415000,"duration":6.893,"attributes":{"forceRecording":true,"tenant_usage.organi…
##[error]Process completed with exit code 1.
```

</details>

### 🗺️ Observability Map (`.github/workflows/observability-map.yml`)

- Latest run on `main`: https://github.com/triggerdotdev/trigger.dev/actions/runs/47027901491 — dark (conclusion: `failure`), 2026-12-03 03:28 UTC
- Dark since: 2026-12-02 03:27 UTC (first run of the current streak)
- Job / step: `🧬 Mutation corpus` → `🧬 Run the corpus`
- Likely cause: AssertionError: expected 27.291970802919707 to be less than or equal to 27.2007299280073 (internal-packages/observability-map/src/mutationCorpus.test.ts:351)

<details><summary>End of the job log</summary>

```
      Tests  2 failed | 54 passed | 2 expected fail (58)
    351|       expect(common.after).toBeLessThanOrEqual(common.before + 1e-9);
   Start at  03:29:01
       |                            ^
   Duration  129.42s (transform 110ms, setup 0ms, import 247ms, tests 129.08s, environment 0ms)
    352|
    353|       // Per route, for the preserving half. The deleting half is exem…
##[error]AssertionError: expected 27.291970802919707 to be less than or equal to 27.2007299280073
```

</details>

### 🚀 Publish Trigger.dev Docker (`.github/workflows/publish.yml`)

- Latest run on `main`: https://github.com/triggerdotdev/trigger.dev/actions/runs/47211780839 — dark (conclusion: `failure`), 2026-12-03 21:55 UTC
- Dark since: 2026-12-03 20:36 UTC (first run of the current streak)
- Job / step: `scan-webapp / Scan` → `Run Trivy image scan`
- Likely cause: 2026-12-03T22:10:14Z	FATAL	Fatal error	run error: image scan error: scan error: scan failed: failed analysis: analyze error: pipeline error: context deadline exceeded

<details><summary>End of the job log</summary>

```
2026-12-03T22:02:57Z	WARN	[secret] The size of the scanned file is too large. It is recommended to use `--skip-files` for this file to avoid high memory consumption.	file_path="triggerdotdev/internal-packages/database/g…
2026-12-03T22:07:36Z	WARN	[secret] The size of the scanned file is too large. It is recommended to use `--skip-files` for this file to avoid high memory consumption.	file_path="triggerdotdev/apps/webapp/build/server/ass…
📣 Notices:
  - Version 0.77.0 of Trivy is now available, current version is 0.70.0
To suppress version checks, run Trivy scans with the --skip-version-check flag
2026-12-03T22:10:14Z	WARN	Provide a higher timeout value, see https://trivy.dev/docs/v0.70/guide/references/troubleshooting#timeout
2026-12-03T22:10:14Z	FATAL	Fatal error	run error: image scan error: scan error: scan failed: failed analysis: analyze error: pipeline error: context deadline exceeded
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining trigger.dev!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
