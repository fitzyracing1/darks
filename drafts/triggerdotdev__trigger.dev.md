<!-- dark-draft: triggerdotdev/trigger.dev -->
<!-- draft-state: ready -->
# Upstream issue draft: triggerdotdev/trigger.dev

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/triggerdotdev/trigger.dev/issues/new
- **Stars:** 16938 · **Generated:** 2026-12-10T18:47:19.002Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("🛡️ E2E Tests: Webapp Auth (full)", "🗺️ Observability Map")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### 🛡️ E2E Tests: Webapp Auth (full) (`.github/workflows/e2e-webapp-auth-full.yml`)

- Latest run on `main`: https://github.com/triggerdotdev/trigger.dev/actions/runs/48468689477 — dark (conclusion: `failure`), 2026-12-10 04:00 UTC
- Dark since: 2026-11-28 04:00 UTC (first run of the current streak)
- Job / step: `🛡️ E2E Auth Tests (full)` → `🛡️ Run Webapp Full Auth E2E Tests`
- Likely cause: {"traceId":"74a431727bad88f20dbcc00509ef88ff","message":"sessionsRepository.listSessions","spanId":"bbafe6fa76339af8","kind":0,"timestamp":1796875388689000,"duration":2207.154,"attributes":{"repository.name":"clickhouse…

<details><summary>End of the job log</summary>

```
{"traceId":"c44c4ccb83a5e41283d5e98897a3872f","message":"api_auth.tenant_usage","spanId":"ef2e2cc84ed15801","kind":0,"timestamp":1796875389134000,"duration":5.01,"attributes":{"forceRecording":true,"tenant_usage.organiz…
{"traceId":"afbedc143df488724cecd5bddb603d54","message":"api_auth.tenant_usage","spanId":"0eac5235ab0cc864","kind":0,"timestamp":1796875389134000,"duration":3.316,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"6c7dfdf458c74e6147a034e668fb2cef","message":"api_auth.tenant_usage","spanId":"9216f20b044a8c9a","kind":0,"timestamp":1796875389134000,"duration":3.116,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"8a71d9d5d2529153a83d83e048e99a65","message":"api_auth.tenant_usage","spanId":"9147017cf1e1bc10","kind":0,"timestamp":1796875389134000,"duration":3.206,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"ebb5fc613c45feae5894491efce8df30","message":"api_auth.tenant_usage","spanId":"5bd2f77680a37727","kind":0,"timestamp":1796875389134000,"duration":3.226,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"62bcacfab6acd43629d551fbb553b654","message":"api_auth.tenant_usage","spanId":"d0cc6ee9cf57a5c6","kind":0,"timestamp":1796875389135000,"duration":3.206,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"537746cd849190bcde8cd012a66a5bf8","message":"api_auth.tenant_usage","spanId":"bc76904189d7df01","kind":0,"timestamp":1796875389135000,"duration":3.106,"attributes":{"forceRecording":true,"tenant_usage.organi…
##[error]Process completed with exit code 1.
```

</details>

### 🗺️ Observability Map (`.github/workflows/observability-map.yml`)

- Latest run on `main`: https://github.com/triggerdotdev/trigger.dev/actions/runs/48464356690 — dark (conclusion: `failure`), 2026-12-10 03:26 UTC
- Dark since: 2026-12-02 03:27 UTC (first run of the current streak)
- Job / step: `🧬 Mutation corpus` → `🧬 Run the corpus`
- Likely cause: AssertionError: expected 27.75855855855856 to be less than or equal to 27.66846846946847 (internal-packages/observability-map/src/mutationCorpus.test.ts:351)

<details><summary>End of the job log</summary>

```
    352|
    353|       // Per route, for the preserving half. The deleting half is exem…
⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯[1/2]⎯
 Test Files  1 failed (1)
      Tests  2 failed | 54 passed | 2 expected fail (58)
   Start at  03:27:02
   Duration  128.01s (transform 136ms, setup 0ms, import 282ms, tests 127.64s, environment 0ms)
##[error]AssertionError: expected 27.75855855855856 to be less than or equal to 27.66846846946847
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining trigger.dev!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
