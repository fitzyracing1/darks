<!-- dark-draft: triggerdotdev/trigger.dev -->
<!-- draft-state: ready -->
# Upstream issue draft: triggerdotdev/trigger.dev

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/triggerdotdev/trigger.dev/issues/new
- **Stars:** 16998 · **Generated:** 2026-12-22T06:43:13.671Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "🛡️ E2E Tests: Webapp Auth (full)" workflow failing on main since 2026-11-28
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **🛡️ E2E Tests: Webapp Auth (full)** workflow (`.github/workflows/e2e-webapp-auth-full.yml`) on `main` has been failing since 2026-11-28. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/triggerdotdev/trigger.dev/actions/runs/50968098357 — dark (conclusion: `failure`), 2026-12-22 04:00 UTC
- Dark since: 2026-11-28 04:00 UTC (first run of the current streak)
- Job / step: `🛡️ E2E Auth Tests (full)` → `🛡️ Run Webapp Full Auth E2E Tests`
- Likely cause: {"traceId":"97993197ff71155e0847b4c1e817923e","message":"api_auth.tenant_usage","spanId":"9bf43523c78597bf","kind":0,"timestamp":1797912181185000,"duration":3.617,"attributes":{"forceRecording":true,"tenant_usage.organi…

<details><summary>End of the job log</summary>

```
{"traceId":"c55e5a36e0b9ca76cc5babd3dd7d45e3","message":"api_auth.tenant_usage","spanId":"c0feba5e1e812a5e","kind":0,"timestamp":1797912181185000,"duration":22.913,"attributes":{"forceRecording":true,"tenant_usage.organ…
{"traceId":"5550551bc83f926a0279a53e3712a7fa","message":"api_auth.tenant_usage","spanId":"70f26317a87149fd","kind":0,"timestamp":1797912181185000,"duration":7.033,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"1d00375e473bbc0226304ef8f1006520","message":"api_auth.tenant_usage","spanId":"e9230d215b10f3f9","kind":0,"timestamp":1797912181185000,"duration":4.228,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"8f9cc589dc1a64ac28cb80f67e3b2515","message":"api_auth.tenant_usage","spanId":"4edb34ef0593e906","kind":0,"timestamp":1797912181185000,"duration":3.847,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"22a351b1ed331aaa92e840baa1a821bc","message":"api_auth.tenant_usage","spanId":"60a10e9d9afdc154","kind":0,"timestamp":1797912181185000,"duration":3.657,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"76d2a02399f3c3360ebf3fc38980f43d","message":"api_auth.tenant_usage","spanId":"137b0a1d742539b6","kind":0,"timestamp":1797912181185000,"duration":3.567,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"97993197ff71155e0847b4c1e817923e","message":"api_auth.tenant_usage","spanId":"9bf43523c78597bf","kind":0,"timestamp":1797912181185000,"duration":3.617,"attributes":{"forceRecording":true,"tenant_usage.organi…
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining trigger.dev!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
