<!-- dark-draft: triggerdotdev/trigger.dev -->
<!-- draft-state: ready -->
# Upstream issue draft: triggerdotdev/trigger.dev

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/triggerdotdev/trigger.dev/issues/new
- **Stars:** 16968 · **Generated:** 2026-12-17T06:42:03.659Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "🛡️ E2E Tests: Webapp Auth (full)" workflow failing on main since 2026-11-28
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **🛡️ E2E Tests: Webapp Auth (full)** workflow (`.github/workflows/e2e-webapp-auth-full.yml`) on `main` has been failing since 2026-11-28. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/triggerdotdev/trigger.dev/actions/runs/49972211031 — dark (conclusion: `failure`), 2026-12-17 04:00 UTC
- Dark since: 2026-11-28 04:00 UTC (first run of the current streak)
- Job / step: `🛡️ E2E Auth Tests (full)` → `🛡️ Run Webapp Full Auth E2E Tests`
- Likely cause: {"traceId":"1763283beadb3e98851868f1839714c3","message":"api_auth.tenant_usage","spanId":"bb71deaab1b37e55","kind":0,"timestamp":1797480179818000,"duration":2.365,"attributes":{"forceRecording":true,"tenant_usage.organi…

<details><summary>End of the job log</summary>

```
{"traceId":"9e02f085a9b8b0970ecc0e72031cff48","message":"api_auth.tenant_usage","spanId":"a08915277c66206e","kind":0,"timestamp":1797480179818000,"duration":2.325,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"a457fa50cbe0a2c4c2740f5b5dd848a8","message":"api_auth.tenant_usage","spanId":"81d05b180dbb151e","kind":0,"timestamp":1797480179818000,"duration":3.206,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"3931bf4341cab0a84f8b7e6e1fa6a823","message":"api_auth.tenant_usage","spanId":"b4010c572c8f7b8a","kind":0,"timestamp":1797480179818000,"duration":2.384,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"fa00b2c3988f7d3acca3d55ca00d71e8","message":"api_auth.tenant_usage","spanId":"64389068ff9f3f08","kind":0,"timestamp":1797480179818000,"duration":3.697,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"221079fa600e33ae5f71ec3a5088cadf","message":"api_auth.tenant_usage","spanId":"4a6f564d951ceefe","kind":0,"timestamp":1797480179818000,"duration":2.334,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"72b79738b3e456ecce700a1e20423ebb","message":"api_auth.tenant_usage","spanId":"59a276acb742d77c","kind":0,"timestamp":1797480179818000,"duration":2.355,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"1763283beadb3e98851868f1839714c3","message":"api_auth.tenant_usage","spanId":"bb71deaab1b37e55","kind":0,"timestamp":1797480179818000,"duration":2.365,"attributes":{"forceRecording":true,"tenant_usage.organi…
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining trigger.dev!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
