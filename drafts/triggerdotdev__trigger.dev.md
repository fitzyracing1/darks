<!-- dark-draft: triggerdotdev/trigger.dev -->
<!-- draft-state: ready -->
# Upstream issue draft: triggerdotdev/trigger.dev

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/triggerdotdev/trigger.dev/issues/new
- **Stars:** 16926 · **Generated:** 2026-12-09T12:47:44.899Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("🛡️ E2E Tests: Webapp Auth (full)", "🗺️ Observability Map")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### 🛡️ E2E Tests: Webapp Auth (full) (`.github/workflows/e2e-webapp-auth-full.yml`)

- Latest run on `main`: https://github.com/triggerdotdev/trigger.dev/actions/runs/48225180001 — dark (conclusion: `failure`), 2026-12-09 04:00 UTC
- Dark since: 2026-11-28 04:00 UTC (first run of the current streak)
- Job / step: `🛡️ E2E Auth Tests (full)` → `🛡️ Run Webapp Full Auth E2E Tests`
- Likely cause: {"traceId":"5e9a9a70194c12dcd120232d91b81cb3","parentId":"4f5a005c29a90ab7","message":"RunEngineTriggerTaskService.call()","spanId":"278ac43ca2b2a33d","kind":0,"timestamp":1796789126506000,"duration":6454.939,"attribute…

<details><summary>End of the job log</summary>

```
{"traceId":"7901ce61bb9c2fa7952642afaa2ba709","message":"api_auth.tenant_usage","spanId":"58a5d107114e9ef3","kind":0,"timestamp":1796789127937000,"duration":8.215,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"1f5e574124f46465d7efffd8357d7d8c","message":"api_auth.tenant_usage","spanId":"b6a6d313095dc82b","kind":0,"timestamp":1796789127937000,"duration":6.823,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"0cac54c1caa78a81e0657e4cfe370fa9","message":"api_auth.tenant_usage","spanId":"eab4961086a3bcb2","kind":0,"timestamp":1796789127937000,"duration":6.953,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"15f3c553bf632af02332b713c29f42bd","message":"api_auth.tenant_usage","spanId":"6ed34ee1d2a3b684","kind":0,"timestamp":1796789127937000,"duration":6.993,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"4df83bea6b1c97666c7290954dfa3c95","message":"api_auth.tenant_usage","spanId":"2d3e639995ddd2f4","kind":0,"timestamp":1796789127937000,"duration":6.762,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"19b8cf09d2771fd95c53412f1118913e","message":"api_auth.tenant_usage","spanId":"ba1dd937275d67a1","kind":0,"timestamp":1796789127937000,"duration":6.802,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"d45a7746e7d3b85a97868b4877c6960f","message":"api_auth.tenant_usage","spanId":"698934491eeb7ccc","kind":0,"timestamp":1796789127937000,"duration":6.813,"attributes":{"forceRecording":true,"tenant_usage.organi…
##[error]Process completed with exit code 1.
```

</details>

### 🗺️ Observability Map (`.github/workflows/observability-map.yml`)

- Latest run on `main`: https://github.com/triggerdotdev/trigger.dev/actions/runs/48220846869 — dark (conclusion: `failure`), 2026-12-09 03:26 UTC
- Dark since: 2026-12-02 03:27 UTC (first run of the current streak)
- Job / step: `🧬 Mutation corpus` → `🧬 Run the corpus`
- Likely cause: AssertionError: expected 27.72826086956522 to be less than or equal to 27.63768116042029 (internal-packages/observability-map/src/mutationCorpus.test.ts:351)

<details><summary>End of the job log</summary>

```
    352|
    353|       // Per route, for the preserving half. The deleting half is exem…
⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯[1/2]⎯
 Test Files  1 failed (1)
      Tests  2 failed | 54 passed | 2 expected fail (58)
   Start at  03:26:48
   Duration  116.98s (transform 117ms, setup 0ms, import 249ms, tests 116.65s, environment 0ms)
##[error]AssertionError: expected 27.72826086956522 to be less than or equal to 27.63768116042029
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining trigger.dev!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
