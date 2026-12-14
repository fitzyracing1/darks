<!-- dark-draft: triggerdotdev/trigger.dev -->
<!-- draft-state: ready -->
# Upstream issue draft: triggerdotdev/trigger.dev

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/triggerdotdev/trigger.dev/issues/new
- **Stars:** 16946 · **Generated:** 2026-12-14T01:04:23.517Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "🛡️ E2E Tests: Webapp Auth (full)" workflow failing on main since 2026-11-28
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **🛡️ E2E Tests: Webapp Auth (full)** workflow (`.github/workflows/e2e-webapp-auth-full.yml`) on `main` has been failing since 2026-11-28. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/triggerdotdev/trigger.dev/actions/runs/49064426659 — dark (conclusion: `failure`), 2026-12-13 04:00 UTC
- Dark since: 2026-11-28 04:00 UTC (first run of the current streak)
- Job / step: `🛡️ E2E Auth Tests (full)` → `🛡️ Run Webapp Full Auth E2E Tests`
- Likely cause: {"traceId":"4c41f13a2057e8bfde67bb64b622fa90","message":"sessionsRepository.listSessions","spanId":"e2fbf79e33e2ee8c","kind":0,"timestamp":1797134583126000,"duration":2522.337,"attributes":{"repository.name":"clickhouse…

<details><summary>End of the job log</summary>

```
{"traceId":"3e979eef372e8232fbab57e455ee4d32","message":"api_auth.tenant_usage","spanId":"59d2ad1a10bdfacc","kind":0,"timestamp":1797134583666000,"duration":4.829,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"ec81aff7c22abe532a556c09ebfc6607","message":"api_auth.tenant_usage","spanId":"10164d7c0706b885","kind":0,"timestamp":1797134583666000,"duration":4.909,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"40c1f770caa74a71f3c8e8f3c8ca39e3","message":"api_auth.tenant_usage","spanId":"979374ac581eb248","kind":0,"timestamp":1797134583666000,"duration":4.829,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"3d8c81c486dc34e90a395162ec909ec0","message":"api_auth.tenant_usage","spanId":"100bb456cf9b1c2e","kind":0,"timestamp":1797134583666000,"duration":5.06,"attributes":{"forceRecording":true,"tenant_usage.organiz…
{"traceId":"2175f91e09046a591b41a266da32a790","message":"api_auth.tenant_usage","spanId":"aa88989804bdb085","kind":0,"timestamp":1797134583666000,"duration":4.799,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"051dd1214808a84473ed8e7d7acdd082","message":"api_auth.tenant_usage","spanId":"fad96c776f25329f","kind":0,"timestamp":1797134583666000,"duration":17.954,"attributes":{"forceRecording":true,"tenant_usage.organ…
{"traceId":"d1197f9ca8f266245fa4824c34465986","message":"api_auth.tenant_usage","spanId":"74f1c6fb6bbcc0cb","kind":0,"timestamp":1797134583666000,"duration":7.374,"attributes":{"forceRecording":true,"tenant_usage.organi…
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining trigger.dev!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
