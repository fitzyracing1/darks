<!-- dark-draft: triggerdotdev/trigger.dev -->
<!-- draft-state: ready -->
# Upstream issue draft: triggerdotdev/trigger.dev

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/triggerdotdev/trigger.dev/issues/new
- **Stars:** 17014 · **Generated:** 2026-12-26T00:48:44.983Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "🛡️ E2E Tests: Webapp Auth (full)" workflow failing on main since 2026-11-28
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **🛡️ E2E Tests: Webapp Auth (full)** workflow (`.github/workflows/e2e-webapp-auth-full.yml`) on `main` has been failing since 2026-11-28. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/triggerdotdev/trigger.dev/actions/runs/51721101406 — dark (conclusion: `failure`), 2026-12-25 04:00 UTC
- Dark since: 2026-11-28 04:00 UTC (first run of the current streak)
- Job / step: `🛡️ E2E Auth Tests (full)` → `🛡️ Run Webapp Full Auth E2E Tests`
- Likely cause: {"traceId":"79a5ace78837550d47ab056c162c5db3","message":"api_auth.tenant_usage","spanId":"7d2f39d877235fc2","kind":0,"timestamp":1798171370978000,"duration":4.208,"attributes":{"forceRecording":true,"tenant_usage.organi…

<details><summary>End of the job log</summary>

```
{"traceId":"7bbb8acfb11a308c863b4a99aafb9f3b","message":"api_auth.tenant_usage","spanId":"90ea997c8ce3aab8","kind":0,"timestamp":1798171370978000,"duration":2.425,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"11354796159346c5f3ba1bee5b57917a","message":"api_auth.tenant_usage","spanId":"bc0f212166431ee1","kind":0,"timestamp":1798171370978000,"duration":2.425,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"0cb029d4553ca259cb167f251eba6f01","message":"api_auth.tenant_usage","spanId":"93ce3676755c8b7b","kind":0,"timestamp":1798171370978000,"duration":23.705,"attributes":{"forceRecording":true,"tenant_usage.organ…
{"traceId":"a3e4a503cec480603164b2b85ca28f46","message":"api_auth.tenant_usage","spanId":"7f72ef555d19ee79","kind":0,"timestamp":1798171370978000,"duration":6.612,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"5d8cdfe8c5c74dc887cc483f5f61203a","message":"api_auth.tenant_usage","spanId":"d5a47b707c072dea","kind":0,"timestamp":1798171370978000,"duration":5,"attributes":{"forceRecording":true,"tenant_usage.organizati…
{"traceId":"ee70531194ea94087a3c7801eb37e80b","message":"api_auth.tenant_usage","spanId":"185323817e872e73","kind":0,"timestamp":1798171370978000,"duration":22.372,"attributes":{"forceRecording":true,"tenant_usage.organ…
{"traceId":"79a5ace78837550d47ab056c162c5db3","message":"api_auth.tenant_usage","spanId":"7d2f39d877235fc2","kind":0,"timestamp":1798171370978000,"duration":4.208,"attributes":{"forceRecording":true,"tenant_usage.organi…
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining trigger.dev!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
