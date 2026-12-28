<!-- dark-draft: triggerdotdev/trigger.dev -->
<!-- draft-state: ready -->
# Upstream issue draft: triggerdotdev/trigger.dev

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/triggerdotdev/trigger.dev/issues/new
- **Stars:** 17026 · **Generated:** 2026-12-28T00:53:19.638Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "🛡️ E2E Tests: Webapp Auth (full)" workflow failing on main since 2026-11-28
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **🛡️ E2E Tests: Webapp Auth (full)** workflow (`.github/workflows/e2e-webapp-auth-full.yml`) on `main` has been failing since 2026-11-28. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/triggerdotdev/trigger.dev/actions/runs/52053958521 — dark (conclusion: `failure`), 2026-12-27 04:00 UTC
- Dark since: 2026-11-28 04:00 UTC (first run of the current streak)
- Job / step: `🛡️ E2E Auth Tests (full)` → `🛡️ Run Webapp Full Auth E2E Tests`
- Likely cause: {"traceId":"f8f1ea9644a71544a9d9c82b852e48d0","message":"api_auth.tenant_usage","spanId":"adec8ea31e7a01dc","kind":0,"timestamp":1798344171488000,"duration":2.275,"attributes":{"forceRecording":true,"tenant_usage.organi…

<details><summary>End of the job log</summary>

```
{"traceId":"3d28271a28ad6cfff5cf3bc09820068a","message":"api_auth.tenant_usage","spanId":"da4483786a686e2e","kind":0,"timestamp":1798344171488000,"duration":2.244,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"98356cd5f1b16194f1c8d730d5e4cfab","message":"api_auth.tenant_usage","spanId":"5115e879a38b34d5","kind":0,"timestamp":1798344171488000,"duration":2.214,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"e0bb5a5dd96c2f5d37bcc21ccff89c42","message":"api_auth.tenant_usage","spanId":"59426afa97073237","kind":0,"timestamp":1798344171488000,"duration":8.886,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"4dfdff4d1d33ef3dc14f1523e546fc72","message":"api_auth.tenant_usage","spanId":"252ecfbace2cf249","kind":0,"timestamp":1798344171488000,"duration":6.582,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"922f4206e916d71988b54be74648fe4f","message":"api_auth.tenant_usage","spanId":"66f2fa85f7987ce8","kind":0,"timestamp":1798344171488000,"duration":2.816,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"4bb904186e1960a6a1b3d7085d86f724","message":"api_auth.tenant_usage","spanId":"3146cdff76ff9203","kind":0,"timestamp":1798344171488000,"duration":2.395,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"f8f1ea9644a71544a9d9c82b852e48d0","message":"api_auth.tenant_usage","spanId":"adec8ea31e7a01dc","kind":0,"timestamp":1798344171488000,"duration":2.275,"attributes":{"forceRecording":true,"tenant_usage.organi…
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining trigger.dev!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
