<!-- dark-draft: triggerdotdev/trigger.dev -->
<!-- draft-state: ready -->
# Upstream issue draft: triggerdotdev/trigger.dev

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/triggerdotdev/trigger.dev/issues/new
- **Stars:** 17010 · **Generated:** 2026-12-24T06:43:42.451Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "🛡️ E2E Tests: Webapp Auth (full)" workflow failing on main since 2026-11-28
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **🛡️ E2E Tests: Webapp Auth (full)** workflow (`.github/workflows/e2e-webapp-auth-full.yml`) on `main` has been failing since 2026-11-28. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/triggerdotdev/trigger.dev/actions/runs/51505271837 — dark (conclusion: `failure`), 2026-12-24 04:00 UTC
- Dark since: 2026-11-28 04:00 UTC (first run of the current streak)
- Job / step: `🛡️ E2E Auth Tests (full)` → `🛡️ Run Webapp Full Auth E2E Tests`
- Likely cause: {"traceId":"6c65ca8879eaabdf6b1fe2fdbbc45b52","message":"api_auth.tenant_usage","spanId":"d2080b46fa2194d4","kind":0,"timestamp":1798084967981000,"duration":2.355,"attributes":{"forceRecording":true,"tenant_usage.organi…

<details><summary>End of the job log</summary>

```
{"traceId":"7d1738530ca3eb368bdc31f4aff05c51","message":"api_auth.tenant_usage","spanId":"be76c2b0eaa11629","kind":0,"timestamp":1798084967980000,"duration":2.224,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"281ef86fb6c8061dbfff64427e7e88ee","message":"api_auth.tenant_usage","spanId":"8ffb8d57905bcf60","kind":0,"timestamp":1798084967980000,"duration":2.234,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"126cc2c2e17f0e783f0bb5981a2f0f88","message":"api_auth.tenant_usage","spanId":"bc3dbafbcf43fa1a","kind":0,"timestamp":1798084967980000,"duration":2.594,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"c21a19845117d2c1f70a74c8fbf136bb","message":"api_auth.tenant_usage","spanId":"f3dab3adf3b8e634","kind":0,"timestamp":1798084967980000,"duration":2.214,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"2035cf41261f3a4f34e7f46525249a6f","message":"api_auth.tenant_usage","spanId":"a14fdb5b219bc2f6","kind":0,"timestamp":1798084967981000,"duration":7.194,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"ab2070c6769958523374f9dd424f080f","message":"api_auth.tenant_usage","spanId":"3ca7125af49af1da","kind":0,"timestamp":1798084967981000,"duration":3.015,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"6c65ca8879eaabdf6b1fe2fdbbc45b52","message":"api_auth.tenant_usage","spanId":"d2080b46fa2194d4","kind":0,"timestamp":1798084967981000,"duration":2.355,"attributes":{"forceRecording":true,"tenant_usage.organi…
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining trigger.dev!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
