<!-- dark-draft: triggerdotdev/trigger.dev -->
<!-- draft-state: ready -->
# Upstream issue draft: triggerdotdev/trigger.dev

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/triggerdotdev/trigger.dev/issues/new
- **Stars:** 16964 · **Generated:** 2026-12-17T00:49:18.339Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "🛡️ E2E Tests: Webapp Auth (full)" workflow failing on main since 2026-11-28
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **🛡️ E2E Tests: Webapp Auth (full)** workflow (`.github/workflows/e2e-webapp-auth-full.yml`) on `main` has been failing since 2026-11-28. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/triggerdotdev/trigger.dev/actions/runs/49714655697 — dark (conclusion: `failure`), 2026-12-16 04:00 UTC
- Dark since: 2026-11-28 04:00 UTC (first run of the current streak)
- Job / step: `🛡️ E2E Auth Tests (full)` → `🛡️ Run Webapp Full Auth E2E Tests`
- Likely cause: {"traceId":"96e5e1d9670675ab62d08a14962c4327","message":"ApiRunListPresenter.call","spanId":"c8c95882b2dab120","kind":1,"timestamp":1797393783575000,"duration":4069.277,"attributes":{"db.datasource":"control-plane-write…

<details><summary>End of the job log</summary>

```
{"traceId":"e087e3af56c87109ea187cb87e626985","message":"api_auth.tenant_usage","spanId":"05c05d8232d383a7","kind":0,"timestamp":1797393785302000,"duration":3.116,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"3d3bbea3bee30a4c5717f5a96d158509","message":"api_auth.tenant_usage","spanId":"c949dabaa5d40a25","kind":0,"timestamp":1797393785302000,"duration":3.156,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"d0e3116d719da4ecbe70703e9a37e6ab","message":"api_auth.tenant_usage","spanId":"b11bfd16d744fa16","kind":0,"timestamp":1797393785302000,"duration":3.326,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"8adb9fa4198c611f966aa40a59e9f3ac","message":"api_auth.tenant_usage","spanId":"44079cc01ca13385","kind":0,"timestamp":1797393785302000,"duration":3.156,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"a4cdf67966947b3dffba847b90f57e13","message":"api_auth.tenant_usage","spanId":"c49270165cd17f83","kind":0,"timestamp":1797393785302000,"duration":3.377,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"c54d23fc0f2d450e70e44375b297059a","parentId":"763944fb4d3bf6fd","message":"doFlushBatch","spanId":"dd4c381fb8f958a7","kind":0,"timestamp":1797393785300000,"duration":2290.404,"attributes":{"event_count":4,"d…
{"traceId":"c54d23fc0f2d450e70e44375b297059a","message":"flushBatch","spanId":"763944fb4d3bf6fd","kind":0,"timestamp":1797393785300000,"duration":2420.131,"attributes":{"flush_id":"c4UTvIrq09XaMfs-kiuar","event_count":4…
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining trigger.dev!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
