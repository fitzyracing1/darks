<!-- dark-draft: triggerdotdev/trigger.dev -->
<!-- draft-state: ready -->
# Upstream issue draft: triggerdotdev/trigger.dev

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/triggerdotdev/trigger.dev/issues/new
- **Stars:** 16905 · **Generated:** 2026-12-06T18:38:05.019Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("🛡️ E2E Tests: Webapp Auth (full)", "🗺️ Observability Map")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### 🛡️ E2E Tests: Webapp Auth (full) (`.github/workflows/e2e-webapp-auth-full.yml`)

- Latest run on `main`: https://github.com/triggerdotdev/trigger.dev/actions/runs/47606045604 — dark (conclusion: `failure`), 2026-12-06 04:00 UTC
- Dark since: 2026-11-28 04:00 UTC (first run of the current streak)
- Job / step: `🛡️ E2E Auth Tests (full)` → `🛡️ Run Webapp Full Auth E2E Tests`
- Likely cause: {"traceId":"9790f72ff68dda8e3fd2ecbd5ed5592f","message":"runsRepository.countRuns","spanId":"26648c19260d7636","kind":0,"timestamp":1796529768007000,"duration":40795.294,"attributes":{"repository.name":"clickhouse","org…

<details><summary>End of the job log</summary>

```
{"traceId":"4361b4ac1c7e65c8ebd8cd698278e0eb","message":"api_auth.tenant_usage","spanId":"ae52977dbb57a6c4","kind":0,"timestamp":1796529770108000,"duration":6.403,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"c9d493ef40791e5db19bd8704446a96b","message":"api_auth.tenant_usage","spanId":"995e99e1a70c3b78","kind":0,"timestamp":1796529770108000,"duration":9.087,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"5f7aa84e9b4535e93bca61ff460c5bcd","message":"api_auth.tenant_usage","spanId":"48f8a17a309af078","kind":0,"timestamp":1796529770108000,"duration":3.737,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"84e223fc65c3f19d039bc1c5089a4edd","message":"api_auth.tenant_usage","spanId":"550a3e512fb34c79","kind":0,"timestamp":1796529770108000,"duration":3.266,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"7e8e1657bf01547e00e9cd82965ec453","message":"api_auth.tenant_usage","spanId":"ab9a0b41fed7d4bb","kind":0,"timestamp":1796529770108000,"duration":3.106,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"66a44bb4374f562f8eb283be0983f560","message":"api_auth.tenant_usage","spanId":"fadc5cd8466c4455","kind":0,"timestamp":1796529770108000,"duration":5.25,"attributes":{"forceRecording":true,"tenant_usage.organiz…
{"traceId":"ad0ccf51dc2c1bd38c30b5fa5c778a18","message":"api_auth.tenant_usage","spanId":"9d27903498810c18","kind":0,"timestamp":1796529770108000,"duration":5.34,"attributes":{"forceRecording":true,"tenant_usage.organiz…
##[error]Process completed with exit code 1.
```

</details>

### 🗺️ Observability Map (`.github/workflows/observability-map.yml`)

- Latest run on `main`: https://github.com/triggerdotdev/trigger.dev/actions/runs/47602846944 — dark (conclusion: `failure`), 2026-12-06 03:21 UTC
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
   Start at  03:22:15
   Duration  107.71s (transform 100ms, setup 0ms, import 221ms, tests 107.41s, environment 0ms)
##[error]AssertionError: expected 27.465454545454545 to be less than or equal to 27.374545455545455
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining trigger.dev!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
