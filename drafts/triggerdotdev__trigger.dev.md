<!-- dark-draft: triggerdotdev/trigger.dev -->
<!-- draft-state: ready -->
# Upstream issue draft: triggerdotdev/trigger.dev

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/triggerdotdev/trigger.dev/issues/new
- **Stars:** 16871 · **Generated:** 2026-12-04T06:48:52.586Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("🛡️ E2E Tests: Webapp Auth (full)", "🗺️ Observability Map", "🚀 Publish Trigger.dev Docker")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### 🛡️ E2E Tests: Webapp Auth (full) (`.github/workflows/e2e-webapp-auth-full.yml`)

- Latest run on `main`: https://github.com/triggerdotdev/trigger.dev/actions/runs/47263348533 — dark (conclusion: `failure`), 2026-12-04 04:00 UTC
- Dark since: 2026-11-28 04:00 UTC (first run of the current streak)
- Job / step: `🛡️ E2E Auth Tests (full)` → `🛡️ Run Webapp Full Auth E2E Tests`
- Likely cause: {"traceId":"44998336cb8d23f63f784760b9b2069a","message":"queryWithStats","spanId":"ab8ece32745130f8","kind":0,"timestamp":1796357008859000,"duration":3027.408,"attributes":{"clickhouse.clientName":"query-clickhouse","cl…

<details><summary>End of the job log</summary>

```
{"traceId":"de9c1931bd04d0499b2de1f162b23a89","message":"api_auth.tenant_usage","spanId":"01731a0f47269a56","kind":0,"timestamp":1796357009554000,"duration":4.298,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"0c2cc2912c9fa5645406e8e95baa3c46","message":"api_auth.tenant_usage","spanId":"d6170a5f9285924c","kind":0,"timestamp":1796357009554000,"duration":3.747,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"a06e081eb5a08eb25362368d9cde74f4","message":"api_auth.tenant_usage","spanId":"e3c1ddd84caea1e9","kind":0,"timestamp":1796357009554000,"duration":3.767,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"c7482aab7a4e9f9a9961504810a41be7","message":"api_auth.tenant_usage","spanId":"e2a3ce5a704a421c","kind":0,"timestamp":1796357009554000,"duration":3.627,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"72d3182f2dec9f6f391aeecc99c37f1a","message":"api_auth.tenant_usage","spanId":"8dc60008e8d120eb","kind":0,"timestamp":1796357009554000,"duration":3.727,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"01337f878b30e457ae5220480a716c5e","message":"api_auth.tenant_usage","spanId":"632e8b87a1c26ab6","kind":0,"timestamp":1796357009554000,"duration":4.058,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"20d092f4654c23fdb931d5f92256b9fc","message":"api_auth.tenant_usage","spanId":"e1d2b68bbb0aa4a1","kind":0,"timestamp":1796357009554000,"duration":7.074,"attributes":{"forceRecording":true,"tenant_usage.organi…
##[error]Process completed with exit code 1.
```

</details>

### 🗺️ Observability Map (`.github/workflows/observability-map.yml`)

- Latest run on `main`: https://github.com/triggerdotdev/trigger.dev/actions/runs/47258699814 — dark (conclusion: `failure`), 2026-12-04 03:22 UTC
- Dark since: 2026-12-02 03:27 UTC (first run of the current streak)
- Job / step: `🧬 Mutation corpus` → `🧬 Run the corpus`
- Likely cause: AssertionError: expected 27.465454545454545 to be less than or equal to 27.374545455545455 (internal-packages/observability-map/src/mutationCorpus.test.ts:351)

<details><summary>End of the job log</summary>

```
 Test Files  1 failed (1)
    352|
    353|       // Per route, for the preserving half. The deleting half is exem…
⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯[1/2]⎯
      Tests  2 failed | 54 passed | 2 expected fail (58)
   Start at  03:23:20
   Duration  134.04s (transform 107ms, setup 0ms, import 244ms, tests 133.71s, environment 0ms)
##[error]AssertionError: expected 27.465454545454545 to be less than or equal to 27.374545455545455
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
