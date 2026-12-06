<!-- dark-draft: triggerdotdev/trigger.dev -->
<!-- draft-state: ready -->
# Upstream issue draft: triggerdotdev/trigger.dev

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/triggerdotdev/trigger.dev/issues/new
- **Stars:** 16896 · **Generated:** 2026-12-06T00:56:59.879Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("🛡️ E2E Tests: Webapp Auth (full)", "🗺️ Observability Map")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### 🛡️ E2E Tests: Webapp Auth (full) (`.github/workflows/e2e-webapp-auth-full.yml`)

- Latest run on `main`: https://github.com/triggerdotdev/trigger.dev/actions/runs/47476294549 — dark (conclusion: `failure`), 2026-12-05 04:00 UTC
- Dark since: 2026-11-28 04:00 UTC (first run of the current streak)
- Job / step: `🛡️ E2E Auth Tests (full)` → `🛡️ Run Webapp Full Auth E2E Tests`
- Likely cause: {"traceId":"ebb38195ecb0a1f586d96503878461db","message":"ApiRunListPresenter.call","spanId":"dcc75e39fd95e9fd","kind":1,"timestamp":1796443416320000,"duration":4110.629,"attributes":{"db.datasource":"control-plane-write…

<details><summary>End of the job log</summary>

```
{"traceId":"7fa4afba578b2d5b92f863754b9d771d","message":"api_auth.tenant_usage","spanId":"271929c585beb14c","kind":0,"timestamp":1796443417580000,"duration":5.15,"attributes":{"forceRecording":true,"tenant_usage.organiz…
{"traceId":"9df9a9e8475a9ecdcd25a02f500e0db4","message":"api_auth.tenant_usage","spanId":"d5cdca19bc73e444","kind":0,"timestamp":1796443417580000,"duration":3.998,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"dc9657ba64766a73fdf6a88a9690101e","message":"api_auth.tenant_usage","spanId":"80b8e83b811510a3","kind":0,"timestamp":1796443417580000,"duration":3.887,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"74297a934bd0665a9c819546ecb1bc77","message":"api_auth.tenant_usage","spanId":"2f1618881281cb56","kind":0,"timestamp":1796443417580000,"duration":3.897,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"df70110c549521d9b067dc77d61f1665","message":"api_auth.tenant_usage","spanId":"3e64d09c6729d96b","kind":0,"timestamp":1796443417580000,"duration":4.037,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"6483f4a1bee016d5c7db9c3bb452739a","message":"api_auth.tenant_usage","spanId":"84a2adc5b0ae7dc4","kind":0,"timestamp":1796443417580000,"duration":4.017,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"84767c0f1a2c9479f063f8dc13991bf3","message":"api_auth.tenant_usage","spanId":"21479ca5a2c4366f","kind":0,"timestamp":1796443417580000,"duration":4.068,"attributes":{"forceRecording":true,"tenant_usage.organi…
##[error]Process completed with exit code 1.
```

</details>

### 🗺️ Observability Map (`.github/workflows/observability-map.yml`)

- Latest run on `main`: https://github.com/triggerdotdev/trigger.dev/actions/runs/47472679126 — dark (conclusion: `failure`), 2026-12-05 03:20 UTC
- Dark since: 2026-12-02 03:27 UTC (first run of the current streak)
- Job / step: `🧬 Mutation corpus` → `🧬 Run the corpus`
- Likely cause: AssertionError: expected 27.465454545454545 to be less than or equal to 27.374545455545455 (internal-packages/observability-map/src/mutationCorpus.test.ts:351)

<details><summary>End of the job log</summary>

```
    352|
    353|       // Per route, for the preserving half. The deleting half is exem…
⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯[1/2]⎯
 Test Files  1 failed (1)
      Tests  2 failed | 54 passed | 2 expected fail (58)
   Start at  03:20:53
   Duration  109.43s (transform 104ms, setup 0ms, import 223ms, tests 109.14s, environment 0ms)
##[error]AssertionError: expected 27.465454545454545 to be less than or equal to 27.374545455545455
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining trigger.dev!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
