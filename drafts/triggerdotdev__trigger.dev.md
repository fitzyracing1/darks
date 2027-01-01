<!-- dark-draft: triggerdotdev/trigger.dev -->
<!-- draft-state: ready -->
# Upstream issue draft: triggerdotdev/trigger.dev

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/triggerdotdev/trigger.dev/issues/new
- **Stars:** 17049 · **Generated:** 2027-01-01T18:36:02.392Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "🛡️ E2E Tests: Webapp Auth (full)" workflow failing on main since 2026-11-28
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **🛡️ E2E Tests: Webapp Auth (full)** workflow (`.github/workflows/e2e-webapp-auth-full.yml`) on `main` has been failing since 2026-11-28. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/triggerdotdev/trigger.dev/actions/runs/53085595924 — dark (conclusion: `failure`), 2027-01-01 04:00 UTC
- Dark since: 2026-11-28 04:00 UTC (first run of the current streak)
- Job / step: `🛡️ E2E Auth Tests (full)` → `🛡️ Run Webapp Full Auth E2E Tests`
- Likely cause: {"traceId":"756ca00d2f8f014ccc96752cb60754aa","message":"api_auth.tenant_usage","spanId":"8f0d6ba8fcd4748f","kind":0,"timestamp":1798776170539000,"duration":1.493,"attributes":{"forceRecording":true,"tenant_usage.organi…

<details><summary>End of the job log</summary>

```
{"traceId":"9ded4c77dad9d01028d214dfa42dc0ac","message":"api_auth.tenant_usage","spanId":"e93a09924f0cd1c6","kind":0,"timestamp":1798776170539000,"duration":1.493,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"19fc6ebd3ff3b9eacba0fbdb886738f8","message":"api_auth.tenant_usage","spanId":"943f2061d33d188f","kind":0,"timestamp":1798776170539000,"duration":1.513,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"b30d594894a625abf0e879ae0afa86dd","message":"api_auth.tenant_usage","spanId":"e5385841f264eab5","kind":0,"timestamp":1798776170539000,"duration":1.673,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"9f0e277ac64d79592af012e752e8f57c","message":"api_auth.tenant_usage","spanId":"d7b9be97f5e0db69","kind":0,"timestamp":1798776170539000,"duration":1.532,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"985baa1bc262eb1f8cc36fad24ad98d4","message":"api_auth.tenant_usage","spanId":"4017d3fdd59b82f3","kind":0,"timestamp":1798776170539000,"duration":1.744,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"2f3babe11199649d98e1e14c6f7f71cc","message":"api_auth.tenant_usage","spanId":"afa1336e70158fc7","kind":0,"timestamp":1798776170539000,"duration":1.623,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"756ca00d2f8f014ccc96752cb60754aa","message":"api_auth.tenant_usage","spanId":"8f0d6ba8fcd4748f","kind":0,"timestamp":1798776170539000,"duration":1.493,"attributes":{"forceRecording":true,"tenant_usage.organi…
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining trigger.dev!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
