<!-- dark-draft: triggerdotdev/trigger.dev -->
<!-- draft-state: ready -->
# Upstream issue draft: triggerdotdev/trigger.dev

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/triggerdotdev/trigger.dev/issues/new
- **Stars:** 16977 · **Generated:** 2026-12-18T18:36:04.820Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "🛡️ E2E Tests: Webapp Auth (full)" workflow failing on main since 2026-11-28
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **🛡️ E2E Tests: Webapp Auth (full)** workflow (`.github/workflows/e2e-webapp-auth-full.yml`) on `main` has been failing since 2026-11-28. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/triggerdotdev/trigger.dev/actions/runs/50221392622 — dark (conclusion: `failure`), 2026-12-18 04:00 UTC
- Dark since: 2026-11-28 04:00 UTC (first run of the current streak)
- Job / step: `🛡️ E2E Auth Tests (full)` → `🛡️ Run Webapp Full Auth E2E Tests`
- Likely cause: {"traceId":"24cd8dcd1823ed777ed6b484bf2fd9b3","message":"api_auth.tenant_usage","spanId":"457d1884875cbb04","kind":0,"timestamp":1797566583354000,"duration":2.685,"attributes":{"forceRecording":true,"tenant_usage.organi…

<details><summary>End of the job log</summary>

```
{"traceId":"145f6c16ff34bf670ba9ddc1bebf0c94","message":"api_auth.tenant_usage","spanId":"47fbc49058979b6a","kind":0,"timestamp":1797566583353000,"duration":4.889,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"2c857cc142015c4229ab7a8ef440d13f","message":"api_auth.tenant_usage","spanId":"03b6396d4fc695e5","kind":0,"timestamp":1797566583353000,"duration":2.495,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"019106777fd0bd405ac9704900d50c4b","message":"api_auth.tenant_usage","spanId":"e47bee73de38b99c","kind":0,"timestamp":1797566583353000,"duration":3.036,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"2eea5bbf16093b1edc1475c9c6da2819","message":"api_auth.tenant_usage","spanId":"46f51439b782d3e3","kind":0,"timestamp":1797566583353000,"duration":2.595,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"2aafaaa929dc901e426d2a8277f75838","message":"api_auth.tenant_usage","spanId":"727efed10c2b5f71","kind":0,"timestamp":1797566583353000,"duration":9.659,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"ab81cbbece9faf5147044e4440599793","message":"api_auth.tenant_usage","spanId":"b9449f19cd954606","kind":0,"timestamp":1797566583354000,"duration":3.316,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"24cd8dcd1823ed777ed6b484bf2fd9b3","message":"api_auth.tenant_usage","spanId":"457d1884875cbb04","kind":0,"timestamp":1797566583354000,"duration":2.685,"attributes":{"forceRecording":true,"tenant_usage.organi…
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining trigger.dev!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
