<!-- dark-draft: triggerdotdev/trigger.dev -->
<!-- draft-state: ready -->
# Upstream issue draft: triggerdotdev/trigger.dev

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/triggerdotdev/trigger.dev/issues/new
- **Stars:** 16988 · **Generated:** 2026-12-20T18:37:50.633Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "🛡️ E2E Tests: Webapp Auth (full)" workflow failing on main since 2026-11-28
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **🛡️ E2E Tests: Webapp Auth (full)** workflow (`.github/workflows/e2e-webapp-auth-full.yml`) on `main` has been failing since 2026-11-28. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/triggerdotdev/trigger.dev/actions/runs/50578493089 — dark (conclusion: `failure`), 2026-12-20 04:00 UTC
- Dark since: 2026-11-28 04:00 UTC (first run of the current streak)
- Job / step: `🛡️ E2E Auth Tests (full)` → `🛡️ Run Webapp Full Auth E2E Tests`
- Likely cause: {"traceId":"03067055f0e0ed8e61c94524e93dbcf0","message":"api_auth.tenant_usage","spanId":"1d4d1b2334cc5ade","kind":0,"timestamp":1797739365768000,"duration":2.816,"attributes":{"forceRecording":true,"tenant_usage.organi…

<details><summary>End of the job log</summary>

```
{"traceId":"d38d5727682f0af778e6ab86f8367dd1","message":"api_auth.tenant_usage","spanId":"805a2f23c041bcdd","kind":0,"timestamp":1797739365768000,"duration":2.555,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"77dde99c171c96033a8fc4b4cd99dfc0","message":"api_auth.tenant_usage","spanId":"d8c126b061548083","kind":0,"timestamp":1797739365768000,"duration":2.364,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"2b8b292be9313bea677c2f4b066bfd10","message":"api_auth.tenant_usage","spanId":"89cc38fd37f08ce7","kind":0,"timestamp":1797739365768000,"duration":2.444,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"2c9e8e4f787ac5070bd516be3d38c49d","message":"api_auth.tenant_usage","spanId":"dc189b7ad776d61a","kind":0,"timestamp":1797739365768000,"duration":2.605,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"91a9de8f40ac487841c92d214e37ec9e","message":"api_auth.tenant_usage","spanId":"3b791e1bed16a9d6","kind":0,"timestamp":1797739365768000,"duration":2.585,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"fdcb2ba79fd00d7aca58135046e58026","message":"api_auth.tenant_usage","spanId":"852fb515df1cb2bf","kind":0,"timestamp":1797739365768000,"duration":2.404,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"03067055f0e0ed8e61c94524e93dbcf0","message":"api_auth.tenant_usage","spanId":"1d4d1b2334cc5ade","kind":0,"timestamp":1797739365768000,"duration":2.816,"attributes":{"forceRecording":true,"tenant_usage.organi…
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining trigger.dev!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
