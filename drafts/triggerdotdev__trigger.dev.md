<!-- dark-draft: triggerdotdev/trigger.dev -->
<!-- draft-state: ready -->
# Upstream issue draft: triggerdotdev/trigger.dev

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/triggerdotdev/trigger.dev/issues/new
- **Stars:** 17009 · **Generated:** 2026-12-24T00:50:04.555Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "🛡️ E2E Tests: Webapp Auth (full)" workflow failing on main since 2026-11-28
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **🛡️ E2E Tests: Webapp Auth (full)** workflow (`.github/workflows/e2e-webapp-auth-full.yml`) on `main` has been failing since 2026-11-28. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/triggerdotdev/trigger.dev/actions/runs/51242880745 — dark (conclusion: `failure`), 2026-12-23 04:00 UTC
- Dark since: 2026-11-28 04:00 UTC (first run of the current streak)
- Job / step: `🛡️ E2E Auth Tests (full)` → `🛡️ Run Webapp Full Auth E2E Tests`
- Likely cause: {"traceId":"48a6770d6f9e63838d5815546666d921","message":"api_auth.tenant_usage","spanId":"28b8cfe0e6d1a591","kind":0,"timestamp":1797998599025000,"duration":2.425,"attributes":{"forceRecording":true,"tenant_usage.organi…

<details><summary>End of the job log</summary>

```
{"traceId":"91ecbe4ab8345b9fb731513dc270119a","message":"api_auth.tenant_usage","spanId":"529fd4aae669cbd7","kind":0,"timestamp":1797998599025000,"duration":2.404,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"e8c02c120cbb139ea3ff488f9cf62a67","message":"api_auth.tenant_usage","spanId":"ca9f497f2b1a3247","kind":0,"timestamp":1797998599025000,"duration":2.284,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"7f65feab43e40f6f1634e255c9ddf938","message":"api_auth.tenant_usage","spanId":"a1aa493d8b07116c","kind":0,"timestamp":1797998599025000,"duration":2.255,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"e8e4cb31565c7c6ffcdb8484f8d8bea4","message":"api_auth.tenant_usage","spanId":"f92a524d891bad73","kind":0,"timestamp":1797998599025000,"duration":2.504,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"135ea24d60955b1b826c21e321dcd986","message":"api_auth.tenant_usage","spanId":"cbf1d79ffe54519a","kind":0,"timestamp":1797998599025000,"duration":2.274,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"c259f2f18ca63209de5b8f2106cb02a8","message":"api_auth.tenant_usage","spanId":"f085aca64a0f5336","kind":0,"timestamp":1797998599025000,"duration":9.608,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"48a6770d6f9e63838d5815546666d921","message":"api_auth.tenant_usage","spanId":"28b8cfe0e6d1a591","kind":0,"timestamp":1797998599025000,"duration":2.425,"attributes":{"forceRecording":true,"tenant_usage.organi…
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining trigger.dev!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
