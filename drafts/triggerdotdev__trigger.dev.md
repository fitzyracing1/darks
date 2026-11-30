<!-- dark-draft: triggerdotdev/trigger.dev -->
<!-- draft-state: ready -->
# Upstream issue draft: triggerdotdev/trigger.dev

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/triggerdotdev/trigger.dev/issues/new
- **Stars:** 16853 · **Generated:** 2026-11-30T18:42:55.068Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "🛡️ E2E Tests: Webapp Auth (full)" workflow failing on main since 2026-11-28
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **🛡️ E2E Tests: Webapp Auth (full)** workflow (`.github/workflows/e2e-webapp-auth-full.yml`) on `main` has been failing since 2026-11-28. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/triggerdotdev/trigger.dev/actions/runs/46350518712 — dark (conclusion: `failure`), 2026-11-30 04:00 UTC
- Dark since: 2026-11-28 04:00 UTC (first run of the current streak)
- Job / step: `🛡️ E2E Auth Tests (full)` → `🛡️ Run Webapp Full Auth E2E Tests`
- Likely cause: {"traceId":"625c2d0f54f53b58c2c61fe8ff65e6d2","message":"enqueue","spanId":"7f36c5c99aa8940b","kind":3,"timestamp":1796011372184000,"duration":398.543,"attributes":{"job_type":"scheduleEmail","job_visibility_timeout_ms"…

<details><summary>End of the job log</summary>

```
{"traceId":"f809d2e2ea3cf95c63de08e3826cb617","message":"api_auth.tenant_usage","spanId":"35778d06bc36b420","kind":0,"timestamp":1796011372234000,"duration":5.901,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"d3d0f0d37674914263c3e38cc56a83a1","message":"api_auth.tenant_usage","spanId":"be8832be04805e70","kind":0,"timestamp":1796011372234000,"duration":5.09,"attributes":{"forceRecording":true,"tenant_usage.organiz…
{"traceId":"b79e5d4ed6c19bc118ded2f3ef44d242","message":"api_auth.tenant_usage","spanId":"91625a6f81d7d1ab","kind":0,"timestamp":1796011372234000,"duration":3.257,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"6215b3de4411f8ff0f36a05258b4e627","message":"api_auth.tenant_usage","spanId":"d4bca84659b56ec4","kind":0,"timestamp":1796011372234000,"duration":3.216,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"da2ba0478ed6c77ff03855494b66e26b","message":"api_auth.tenant_usage","spanId":"12db7a8aeb067d42","kind":0,"timestamp":1796011372234000,"duration":3.096,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"552ad734516f64c51ccd70316e259047","message":"api_auth.tenant_usage","spanId":"a9e48625669b6f08","kind":0,"timestamp":1796011372234000,"duration":3.146,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"fcf68cda77b5162c7828cfe61adbda2a","message":"api_auth.tenant_usage","spanId":"0c860efc9d3861ff","kind":0,"timestamp":1796011372234000,"duration":3.116,"attributes":{"forceRecording":true,"tenant_usage.organi…
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining trigger.dev!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
