<!-- dark-draft: triggerdotdev/trigger.dev -->
<!-- draft-state: ready -->
# Upstream issue draft: triggerdotdev/trigger.dev

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/triggerdotdev/trigger.dev/issues/new
- **Stars:** 16997 · **Generated:** 2026-12-21T12:40:06.397Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "🛡️ E2E Tests: Webapp Auth (full)" workflow failing on main since 2026-11-28
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **🛡️ E2E Tests: Webapp Auth (full)** workflow (`.github/workflows/e2e-webapp-auth-full.yml`) on `main` has been failing since 2026-11-28. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/triggerdotdev/trigger.dev/actions/runs/50725023909 — dark (conclusion: `failure`), 2026-12-21 04:00 UTC
- Dark since: 2026-11-28 04:00 UTC (first run of the current streak)
- Job / step: `🛡️ E2E Auth Tests (full)` → `🛡️ Run Webapp Full Auth E2E Tests`
- Likely cause: {"traceId":"4d7790bf87e8c525b819aee510b9c45e","message":"api_auth.tenant_usage","spanId":"4aaf7d4258310114","kind":0,"timestamp":1797825833080000,"duration":2.675,"attributes":{"forceRecording":true,"tenant_usage.organi…

<details><summary>End of the job log</summary>

```
{"traceId":"f1a16fcfb9fae23c298c8ec3920c0a04","message":"api_auth.tenant_usage","spanId":"400d3da6563175a4","kind":0,"timestamp":1797825833080000,"duration":2.605,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"5e31bcd17e16762d1e77a87cbf3299be","message":"api_auth.tenant_usage","spanId":"002fd97736f99749","kind":0,"timestamp":1797825833080000,"duration":2.645,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"6cf455bb4f657e950faf28585e14d63d","message":"api_auth.tenant_usage","spanId":"d866e4f2690f941c","kind":0,"timestamp":1797825833080000,"duration":2.705,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"ed33aedebc6470bd7e5a945e1a31a1b0","message":"api_auth.tenant_usage","spanId":"8dded5b80fc283b8","kind":0,"timestamp":1797825833080000,"duration":2.716,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"df281c1d5f2bd0286eb7a1dd5d3284d9","message":"api_auth.tenant_usage","spanId":"45b58243947bd597","kind":0,"timestamp":1797825833080000,"duration":3.777,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"5a33fe3bf15cfb8a73635bb098f31a35","message":"api_auth.tenant_usage","spanId":"298858346e4bca35","kind":0,"timestamp":1797825833080000,"duration":2.655,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"4d7790bf87e8c525b819aee510b9c45e","message":"api_auth.tenant_usage","spanId":"4aaf7d4258310114","kind":0,"timestamp":1797825833080000,"duration":2.675,"attributes":{"forceRecording":true,"tenant_usage.organi…
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining trigger.dev!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
