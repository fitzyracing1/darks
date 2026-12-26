<!-- dark-draft: triggerdotdev/trigger.dev -->
<!-- draft-state: ready -->
# Upstream issue draft: triggerdotdev/trigger.dev

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/triggerdotdev/trigger.dev/issues/new
- **Stars:** 17018 · **Generated:** 2026-12-26T18:33:59.039Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "🛡️ E2E Tests: Webapp Auth (full)" workflow failing on main since 2026-11-28
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **🛡️ E2E Tests: Webapp Auth (full)** workflow (`.github/workflows/e2e-webapp-auth-full.yml`) on `main` has been failing since 2026-11-28. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/triggerdotdev/trigger.dev/actions/runs/51893840802 — dark (conclusion: `failure`), 2026-12-26 04:00 UTC
- Dark since: 2026-11-28 04:00 UTC (first run of the current streak)
- Job / step: `🛡️ E2E Auth Tests (full)` → `🛡️ Run Webapp Full Auth E2E Tests`
- Likely cause: {"traceId":"852fba6e1dfe35cb535fd7976bc68ca9","message":"api_auth.tenant_usage","spanId":"cf36f09e7d69e16f","kind":0,"timestamp":1798257781995000,"duration":2.345,"attributes":{"forceRecording":true,"tenant_usage.organi…

<details><summary>End of the job log</summary>

```
{"traceId":"616d97ad526908c090fcd34793577aa3","message":"api_auth.tenant_usage","spanId":"e4b1005c5314f39b","kind":0,"timestamp":1798257781995000,"duration":2.846,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"f1b641c7ae96b17730abeedf10aca91d","message":"api_auth.tenant_usage","spanId":"f6a117eae4d82102","kind":0,"timestamp":1798257781995000,"duration":2.304,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"cf43b90edab57103d70e5f853e4a8c67","message":"api_auth.tenant_usage","spanId":"dc5e3bf894394cb1","kind":0,"timestamp":1798257781995000,"duration":2.465,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"d8aa15971920260c3bfbbdf4aece0f18","message":"api_auth.tenant_usage","spanId":"d4a55c7bc7b3c65a","kind":0,"timestamp":1798257781995000,"duration":2.315,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"d331e583d80748e9182da22641155d02","message":"api_auth.tenant_usage","spanId":"6d1f85f07fa86578","kind":0,"timestamp":1798257781995000,"duration":2.534,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"db70d48e39294f6085dcbacf05cae372","message":"api_auth.tenant_usage","spanId":"ce3e8f2e5237edba","kind":0,"timestamp":1798257781995000,"duration":2.375,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"852fba6e1dfe35cb535fd7976bc68ca9","message":"api_auth.tenant_usage","spanId":"cf36f09e7d69e16f","kind":0,"timestamp":1798257781995000,"duration":2.345,"attributes":{"forceRecording":true,"tenant_usage.organi…
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining trigger.dev!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
