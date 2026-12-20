<!-- dark-draft: triggerdotdev/trigger.dev -->
<!-- draft-state: ready -->
# Upstream issue draft: triggerdotdev/trigger.dev

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/triggerdotdev/trigger.dev/issues/new
- **Stars:** 16986 · **Generated:** 2026-12-20T00:49:26.794Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "🛡️ E2E Tests: Webapp Auth (full)" workflow failing on main since 2026-11-28
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **🛡️ E2E Tests: Webapp Auth (full)** workflow (`.github/workflows/e2e-webapp-auth-full.yml`) on `main` has been failing since 2026-11-28. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/triggerdotdev/trigger.dev/actions/runs/50440780709 — dark (conclusion: `failure`), 2026-12-19 04:00 UTC
- Dark since: 2026-11-28 04:00 UTC (first run of the current streak)
- Job / step: `🛡️ E2E Auth Tests (full)` → `🛡️ Run Webapp Full Auth E2E Tests`
- Likely cause: {"traceId":"b748bbb129ce4f47ff7528c3ed83e876","message":"api_auth.tenant_usage","spanId":"52f408f93d6b5aa7","kind":0,"timestamp":1797652984861000,"duration":5.641,"attributes":{"forceRecording":true,"tenant_usage.organi…

<details><summary>End of the job log</summary>

```
{"traceId":"769ad0275d6f8a0a6f6de689de6fcbd8","message":"api_auth.tenant_usage","spanId":"4b83bc912efc3baa","kind":0,"timestamp":1797652984861000,"duration":3.787,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"faaa628c68a370ba3b0e73520acbaab2","message":"api_auth.tenant_usage","spanId":"73fcb87fcf30225d","kind":0,"timestamp":1797652984861000,"duration":4.278,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"d23e5a823424ee416182bd0f394ba0d9","message":"api_auth.tenant_usage","spanId":"559f7a57c6c56bcf","kind":0,"timestamp":1797652984861000,"duration":3.887,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"01481b2b9752a47c94fc100522c2d642","message":"api_auth.tenant_usage","spanId":"3cb61585a85dcca7","kind":0,"timestamp":1797652984861000,"duration":5.12,"attributes":{"forceRecording":true,"tenant_usage.organiz…
{"traceId":"532b0b2b6ce3041f66e372b26da3b2cf","message":"api_auth.tenant_usage","spanId":"f6e4e6d5307f5ef0","kind":0,"timestamp":1797652984861000,"duration":4.258,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"a46e3e4ff543d3cefe594b5e123da832","message":"api_auth.tenant_usage","spanId":"358865bdb664fe0a","kind":0,"timestamp":1797652984861000,"duration":4.379,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"b748bbb129ce4f47ff7528c3ed83e876","message":"api_auth.tenant_usage","spanId":"52f408f93d6b5aa7","kind":0,"timestamp":1797652984861000,"duration":5.641,"attributes":{"forceRecording":true,"tenant_usage.organi…
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining trigger.dev!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
