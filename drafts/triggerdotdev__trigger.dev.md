<!-- dark-draft: triggerdotdev/trigger.dev -->
<!-- draft-state: ready -->
# Upstream issue draft: triggerdotdev/trigger.dev

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/triggerdotdev/trigger.dev/issues/new
- **Stars:** 16946 · **Generated:** 2026-12-12T06:49:45.236Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "🛡️ E2E Tests: Webapp Auth (full)" workflow failing on main since 2026-11-28
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **🛡️ E2E Tests: Webapp Auth (full)** workflow (`.github/workflows/e2e-webapp-auth-full.yml`) on `main` has been failing since 2026-11-28. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/triggerdotdev/trigger.dev/actions/runs/48928325027 — dark (conclusion: `failure`), 2026-12-12 04:00 UTC
- Dark since: 2026-11-28 04:00 UTC (first run of the current streak)
- Job / step: `🛡️ E2E Auth Tests (full)` → `🛡️ Run Webapp Full Auth E2E Tests`
- Likely cause: Tests  4 failed | 289 passed (293)

<details><summary>End of the job log</summary>

```
{"traceId":"271e802f2e2e05e02e00604eb5e83d6b","message":"api_auth.tenant_usage","spanId":"c9940413f979b3a7","kind":0,"timestamp":1797048208624000,"duration":2.374,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"c7cc59e2c30c40ee32c0d46c1d4c5dd9","message":"api_auth.tenant_usage","spanId":"457691bd73f3fd06","kind":0,"timestamp":1797048208624000,"duration":2.365,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"4146b4d71e1aaefdc388fd396b48f56d","message":"api_auth.tenant_usage","spanId":"0b45364921987a6f","kind":0,"timestamp":1797048208624000,"duration":2.374,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"3329d0dcead4198953d2eb141fcc754d","message":"api_auth.tenant_usage","spanId":"401f09d11d24146c","kind":0,"timestamp":1797048208624000,"duration":2.365,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"db2032579d39d496e9e0355f4276a26d","message":"api_auth.tenant_usage","spanId":"fdcc37630d5fe5de","kind":0,"timestamp":1797048208624000,"duration":2.334,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"db679f464c148d024878ffbebd843f73","message":"api_auth.tenant_usage","spanId":"6e515bd2164ee4b8","kind":0,"timestamp":1797048208624000,"duration":2.345,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"5606d5bd76e7c7cc828fe544f6f48805","message":"api_auth.tenant_usage","spanId":"4e119377c68f366a","kind":0,"timestamp":1797048208624000,"duration":2.334,"attributes":{"forceRecording":true,"tenant_usage.organi…
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining trigger.dev!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
