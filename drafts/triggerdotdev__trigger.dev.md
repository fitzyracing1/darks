<!-- dark-draft: triggerdotdev/trigger.dev -->
<!-- draft-state: ready -->
# Upstream issue draft: triggerdotdev/trigger.dev

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/triggerdotdev/trigger.dev/issues/new
- **Stars:** 16943 · **Generated:** 2026-12-11T12:47:31.333Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("🛡️ E2E Tests: Webapp Auth (full)", "🗺️ Observability Map", "🚀 Publish Trigger.dev Docker")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### 🛡️ E2E Tests: Webapp Auth (full) (`.github/workflows/e2e-webapp-auth-full.yml`)

- Latest run on `main`: https://github.com/triggerdotdev/trigger.dev/actions/runs/48710031433 — dark (conclusion: `failure`), 2026-12-11 04:00 UTC
- Dark since: 2026-11-28 04:00 UTC (first run of the current streak)
- Job / step: `🛡️ E2E Auth Tests (full)` → `🛡️ Run Webapp Full Auth E2E Tests`
- Likely cause: {"traceId":"a3e79c1b121bc3aa93e9064422e64746","parentId":"5d2e8ac909b50fee","message":"enqueue","spanId":"f95e71ce612b5dfe","kind":3,"timestamp":1796961823603000,"duration":3546.15,"attributes":{"job_type":"expireRun","…

<details><summary>End of the job log</summary>

```
{"traceId":"bd27a0deaec568ea902fcf07e2a121b8","message":"api_auth.tenant_usage","spanId":"b4dfb46d668864c7","kind":0,"timestamp":1796961825594000,"duration":5.791,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"8ed26a501034a2bc6b9677ea7398de10","message":"api_auth.tenant_usage","spanId":"66489429c0e34088","kind":0,"timestamp":1796961825594000,"duration":6.422,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"de634e5f915c41da530ea8389d89eabf","message":"api_auth.tenant_usage","spanId":"539c4097a2343104","kind":0,"timestamp":1796961825594000,"duration":7.324,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"590f890bd3f2d12a4cd7038c545dc196","message":"api_auth.tenant_usage","spanId":"c375421b1ff39082","kind":0,"timestamp":1796961825594000,"duration":5.651,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"b0898553060613f5be06b011f02cb890","message":"api_auth.tenant_usage","spanId":"5520669b4c72769a","kind":0,"timestamp":1796961825594000,"duration":5.901,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"56a3c5b7f00dd8ce9b250c7be6716f1a","message":"api_auth.tenant_usage","spanId":"4cee6805c199fafa","kind":0,"timestamp":1796961825594000,"duration":6.903,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"0a576ee28b274dee1f12613c5089cd89","message":"api_auth.tenant_usage","spanId":"0d50c0e076720b3a","kind":0,"timestamp":1796961825594000,"duration":5.641,"attributes":{"forceRecording":true,"tenant_usage.organi…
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

### 🚀 Publish Trigger.dev Docker (`.github/workflows/publish.yml`)

- Latest run on `main`: https://github.com/triggerdotdev/trigger.dev/actions/runs/48780950614 — dark (conclusion: `failure`), 2026-12-11 12:17 UTC
- Dark since: 2026-12-11 12:17 UTC (first run of the current streak)
- Job / step: `units / webapp / 🧪 Unit Tests: Webapp (1, 6)` → `🧪 Run Webapp Unit Tests`
- Likely cause: webapp#test: command (/home/runner/work/trigger.dev/trigger.dev/apps/webapp) /home/runner/setup-pnpm/node_modules/.bin/bin/pnpm run test --run --reporter=default --reporter=blob --shard=1/6 --passWithNoTests exited (1)

<details><summary>End of the job log</summary>

```
{"timestamp":"2026-12-11T12:18:37.898Z","name":"RunEngineWorker","message":"All workers and subscribers shut down.","level":"log"}
stdout | test/engine/streamBatchItems.test.ts > StreamBatchItemsService > should return sealed=true when batch is COMPLETED before Phase 2 retry arrives (TRI-9944)
{"type":"setup","order":11,"resource":"redisContainer: started","timestamp":"2026-12-11T12:18:37.899Z","testName":"should return sealed=true when batch is COMPLETED before Phase 2 retry arrives (TRI-9944)","containerNam…
stdout | test/engine/streamBatchItems.test.ts > StreamBatchItemsService > should return sealed=true when batch is COMPLETED before Phase 2 retry arrives (TRI-9944)
Redis options {
  host: 'localhost',
  port: 32797,
##[error]webapp#test: command (/home/runner/work/trigger.dev/trigger.dev/apps/webapp) /home/runner/setup-pnpm/node_modules/.bin/bin/pnpm run test --run --reporter=default --reporter=blob --shard=1/6 --passWithNoTests ex…
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining trigger.dev!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
