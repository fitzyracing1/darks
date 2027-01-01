<!-- dark-draft: triggerdotdev/trigger.dev -->
<!-- draft-state: ready -->
# Upstream issue draft: triggerdotdev/trigger.dev

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/triggerdotdev/trigger.dev/issues/new
- **Stars:** 17047 · **Generated:** 2027-01-01T00:52:52.184Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "🛡️ E2E Tests: Webapp Auth (full)" workflow failing on main since 2026-11-28
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **🛡️ E2E Tests: Webapp Auth (full)** workflow (`.github/workflows/e2e-webapp-auth-full.yml`) on `main` has been failing since 2026-11-28. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/triggerdotdev/trigger.dev/actions/runs/52897992819 — dark (conclusion: `failure`), 2026-12-31 04:00 UTC
- Dark since: 2026-11-28 04:00 UTC (first run of the current streak)
- Job / step: `🛡️ E2E Auth Tests (full)` → `🛡️ Run Webapp Full Auth E2E Tests`
- Likely cause: {"traceId":"b997f9010b9c10ab9f19765a5e524195","message":"api_auth.tenant_usage","spanId":"dea7cc94e7b8e6aa","kind":0,"timestamp":1798689757672000,"duration":2.224,"attributes":{"forceRecording":true,"tenant_usage.organi…

<details><summary>End of the job log</summary>

```
{"traceId":"fbe2c2999431bb5edb6af369f9457d6c","message":"api_auth.tenant_usage","spanId":"7780f59ac0fafea9","kind":0,"timestamp":1798689757671000,"duration":2.315,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"fb98bcf26e595c7d4f3fbdb5b2deaf27","message":"api_auth.tenant_usage","spanId":"29d3d417ab366cf7","kind":0,"timestamp":1798689757671000,"duration":2.204,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"9b44c6f44e6590140c7737b2307a12e4","message":"api_auth.tenant_usage","spanId":"3e4c2387df03e6a7","kind":0,"timestamp":1798689757671000,"duration":2.264,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"3cc7030333a7d2baedb4e7c5362371d0","message":"api_auth.tenant_usage","spanId":"ef32b1a65241731a","kind":0,"timestamp":1798689757672000,"duration":2.284,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"3c9d146618adccbbb373512eb88d6826","message":"api_auth.tenant_usage","spanId":"764abb5b798fbe73","kind":0,"timestamp":1798689757672000,"duration":3.156,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"b7573e632bbbcc24f8aac4c86c6b477e","message":"api_auth.tenant_usage","spanId":"08421c078ee17e7c","kind":0,"timestamp":1798689757672000,"duration":2.244,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"b997f9010b9c10ab9f19765a5e524195","message":"api_auth.tenant_usage","spanId":"dea7cc94e7b8e6aa","kind":0,"timestamp":1798689757672000,"duration":2.224,"attributes":{"forceRecording":true,"tenant_usage.organi…
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining trigger.dev!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
