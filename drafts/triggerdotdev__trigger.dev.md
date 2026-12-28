<!-- dark-draft: triggerdotdev/trigger.dev -->
<!-- draft-state: ready -->
# Upstream issue draft: triggerdotdev/trigger.dev

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/triggerdotdev/trigger.dev/issues/new
- **Stars:** 17029 · **Generated:** 2026-12-28T06:52:34.343Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "🛡️ E2E Tests: Webapp Auth (full)" workflow failing on main since 2026-11-28
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **🛡️ E2E Tests: Webapp Auth (full)** workflow (`.github/workflows/e2e-webapp-auth-full.yml`) on `main` has been failing since 2026-11-28. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/triggerdotdev/trigger.dev/actions/runs/52220944980 — dark (conclusion: `failure`), 2026-12-28 04:00 UTC
- Dark since: 2026-11-28 04:00 UTC (first run of the current streak)
- Job / step: `🛡️ E2E Auth Tests (full)` → `🛡️ Run Webapp Full Auth E2E Tests`
- Likely cause: {"traceId":"53429a265b38d05f2d7d984a26b17d40","message":"flushBatch","spanId":"67c992962788dd53","kind":0,"timestamp":1798430557838000,"duration":6104.977,"attributes":{"flush_id":"Qc1fQjP55PC_xUnoNZhtO","event_count":4…

<details><summary>End of the job log</summary>

```
{"traceId":"1030009a81dd2a94d15bae81775d784f","message":"api_auth.tenant_usage","spanId":"868b3eeadba5fadb","kind":0,"timestamp":1798430557844000,"duration":2.384,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"0e9e214fa7742df30f69954d6a34db84","message":"api_auth.tenant_usage","spanId":"f90c86be502947bc","kind":0,"timestamp":1798430557844000,"duration":2.455,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"658e9d8138697375253f8ef1ce408fa6","message":"api_auth.tenant_usage","spanId":"4208824ee74b659e","kind":0,"timestamp":1798430557844000,"duration":2.415,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"111281c45e0f3914d9f8a12d82fefa0a","message":"api_auth.tenant_usage","spanId":"363ea1bac50c247a","kind":0,"timestamp":1798430557844000,"duration":2.374,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"047f7c04cb21be6c3a56bbea46f8076f","message":"api_auth.tenant_usage","spanId":"ff57d748f93a4309","kind":0,"timestamp":1798430557844000,"duration":2.425,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"53429a265b38d05f2d7d984a26b17d40","parentId":"67c992962788dd53","message":"doFlushBatch","spanId":"90180ad90536a29e","kind":0,"timestamp":1798430557838000,"duration":5950.784,"attributes":{"event_count":4,"d…
{"traceId":"53429a265b38d05f2d7d984a26b17d40","message":"flushBatch","spanId":"67c992962788dd53","kind":0,"timestamp":1798430557838000,"duration":6104.977,"attributes":{"flush_id":"Qc1fQjP55PC_xUnoNZhtO","event_count":4…
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining trigger.dev!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
