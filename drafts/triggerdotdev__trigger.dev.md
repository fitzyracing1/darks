<!-- dark-draft: triggerdotdev/trigger.dev -->
<!-- draft-state: ready -->
# Upstream issue draft: triggerdotdev/trigger.dev

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/triggerdotdev/trigger.dev/issues/new
- **Stars:** 16948 · **Generated:** 2026-12-14T12:47:07.984Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "🛡️ E2E Tests: Webapp Auth (full)" workflow failing on main since 2026-11-28
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **🛡️ E2E Tests: Webapp Auth (full)** workflow (`.github/workflows/e2e-webapp-auth-full.yml`) on `main` has been failing since 2026-11-28. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/triggerdotdev/trigger.dev/actions/runs/49209256020 — dark (conclusion: `failure`), 2026-12-14 04:00 UTC
- Dark since: 2026-11-28 04:00 UTC (first run of the current streak)
- Job / step: `🛡️ E2E Auth Tests (full)` → `🛡️ Run Webapp Full Auth E2E Tests`
- Likely cause: {"traceId":"db0935c928dd4cf4e1d08e24129473b7","message":"sessionsRepository.listSessions","spanId":"92ae6a97898d012a","kind":0,"timestamp":1797221040042000,"duration":2450.908,"attributes":{"repository.name":"clickhouse…

<details><summary>End of the job log</summary>

```
{"traceId":"1c286908fbf4d61561ec130c94abce1d","message":"api_auth.tenant_usage","spanId":"756714e2ed24df47","kind":0,"timestamp":1797221040640000,"duration":3.947,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"3859044b1d88ffe02fde42147fb0de9b","message":"api_auth.tenant_usage","spanId":"c825227ad5c62112","kind":0,"timestamp":1797221040640000,"duration":3.957,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"92b7538209c56522743d13de5fd5fc44","message":"api_auth.tenant_usage","spanId":"891d97b2b08b4e8c","kind":0,"timestamp":1797221040640000,"duration":4.648,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"5dd0f1cd119b0c87c4b29f11284653fa","message":"api_auth.tenant_usage","spanId":"b4ec873e0fa665c9","kind":0,"timestamp":1797221040640000,"duration":4.038,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"e318cbbf977583c7a0e6c7a992613b4b","message":"api_auth.tenant_usage","spanId":"ab11388f97e3d829","kind":0,"timestamp":1797221040640000,"duration":3.897,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"c4c3b935783a192cbe0b10057af9e579","message":"api_auth.tenant_usage","spanId":"74b1b28c2a965398","kind":0,"timestamp":1797221040640000,"duration":3.767,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"01550c7217c2c399eb240bfbe097f438","message":"api_auth.tenant_usage","spanId":"e2420c4dda4ae485","kind":0,"timestamp":1797221040640000,"duration":3.867,"attributes":{"forceRecording":true,"tenant_usage.organi…
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining trigger.dev!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
