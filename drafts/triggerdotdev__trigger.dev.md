<!-- dark-draft: triggerdotdev/trigger.dev -->
<!-- draft-state: ready -->
# Upstream issue draft: triggerdotdev/trigger.dev

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/triggerdotdev/trigger.dev/issues/new
- **Stars:** 17040 · **Generated:** 2026-12-30T00:49:43.865Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "🛡️ E2E Tests: Webapp Auth (full)" workflow failing on main since 2026-11-28
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **🛡️ E2E Tests: Webapp Auth (full)** workflow (`.github/workflows/e2e-webapp-auth-full.yml`) on `main` has been failing since 2026-11-28. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/triggerdotdev/trigger.dev/actions/runs/52445873760 — dark (conclusion: `failure`), 2026-12-29 04:04 UTC
- Dark since: 2026-11-28 04:00 UTC (first run of the current streak)
- Job / step: `🛡️ E2E Auth Tests (full)` → `🛡️ Run Webapp Full Auth E2E Tests`
- Likely cause: {"traceId":"d1e4d60320c5dd2e5e65815ea119efbf","message":"api_auth.tenant_usage","spanId":"b66d0aff6630d37b","kind":0,"timestamp":1798517204831000,"duration":2.414,"attributes":{"forceRecording":true,"tenant_usage.organi…

<details><summary>End of the job log</summary>

```
{"traceId":"dad441058cfbb49d3a3e6ad8387eed1d","message":"api_auth.tenant_usage","spanId":"40cb906918fecfd3","kind":0,"timestamp":1798517204831000,"duration":2.395,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"9bd861d26632ead0cf3b7a65ce3aa2ce","message":"api_auth.tenant_usage","spanId":"e729bdca959f4a95","kind":0,"timestamp":1798517204831000,"duration":2.424,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"00ef98b00ee75980baaa5169e2ff06ad","message":"api_auth.tenant_usage","spanId":"96ea632fce14972d","kind":0,"timestamp":1798517204831000,"duration":2.455,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"647e8010b38bc85e5d1061151a46d3e9","message":"api_auth.tenant_usage","spanId":"94a8ed99f8b3811d","kind":0,"timestamp":1798517204831000,"duration":2.385,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"caf39c8d66328afc763e43b5a593676b","message":"api_auth.tenant_usage","spanId":"5efd5033d2db232c","kind":0,"timestamp":1798517204831000,"duration":2.424,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"595e906949e82b55a47e4b696de52300","message":"api_auth.tenant_usage","spanId":"d7d48c08ba4f3990","kind":0,"timestamp":1798517204831000,"duration":2.484,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"d1e4d60320c5dd2e5e65815ea119efbf","message":"api_auth.tenant_usage","spanId":"b66d0aff6630d37b","kind":0,"timestamp":1798517204831000,"duration":2.414,"attributes":{"forceRecording":true,"tenant_usage.organi…
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining trigger.dev!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
