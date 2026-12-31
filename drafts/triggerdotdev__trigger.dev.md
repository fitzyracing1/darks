<!-- dark-draft: triggerdotdev/trigger.dev -->
<!-- draft-state: ready -->
# Upstream issue draft: triggerdotdev/trigger.dev

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/triggerdotdev/trigger.dev/issues/new
- **Stars:** 17044 · **Generated:** 2026-12-31T00:48:19.808Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "🛡️ E2E Tests: Webapp Auth (full)" workflow failing on main since 2026-11-28
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **🛡️ E2E Tests: Webapp Auth (full)** workflow (`.github/workflows/e2e-webapp-auth-full.yml`) on `main` has been failing since 2026-11-28. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/triggerdotdev/trigger.dev/actions/runs/52675460161 — dark (conclusion: `failure`), 2026-12-30 04:00 UTC
- Dark since: 2026-11-28 04:00 UTC (first run of the current streak)
- Job / step: `🛡️ E2E Auth Tests (full)` → `🛡️ Run Webapp Full Auth E2E Tests`
- Likely cause: {"traceId":"df1d6e4cf7048b908cec1b490961dce5","message":"api_auth.tenant_usage","spanId":"1912a80be01161ee","kind":0,"timestamp":1798603357813000,"duration":2.484,"attributes":{"forceRecording":true,"tenant_usage.organi…

<details><summary>End of the job log</summary>

```
{"traceId":"f7a5fd0459751c206991fb8e5d3d9edb","message":"api_auth.tenant_usage","spanId":"cb197a8bbeb6e7bd","kind":0,"timestamp":1798603357813000,"duration":2.384,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"912c942d82967857b4fa014ea6e1a321","message":"api_auth.tenant_usage","spanId":"bffc651638299db5","kind":0,"timestamp":1798603357813000,"duration":2.445,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"f706233fbaf760560fcd1284acc99433","message":"api_auth.tenant_usage","spanId":"0e19a83866c8b19c","kind":0,"timestamp":1798603357813000,"duration":2.395,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"e9a7a15fd7a8a4db2bbf102b5a5fc74c","message":"api_auth.tenant_usage","spanId":"15c6a96d53fac1d5","kind":0,"timestamp":1798603357813000,"duration":2.405,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"30519ba3c28308c99fe29cdaa6988ff7","message":"api_auth.tenant_usage","spanId":"77c3300c96247177","kind":0,"timestamp":1798603357813000,"duration":2.415,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"f0ed195cfa1dfb4b12fb44300e3d6bcd","message":"api_auth.tenant_usage","spanId":"f1c43391af0725f0","kind":0,"timestamp":1798603357813000,"duration":6.633,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"df1d6e4cf7048b908cec1b490961dce5","message":"api_auth.tenant_usage","spanId":"1912a80be01161ee","kind":0,"timestamp":1798603357813000,"duration":2.484,"attributes":{"forceRecording":true,"tenant_usage.organi…
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining trigger.dev!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
