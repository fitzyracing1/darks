<!-- dark-draft: triggerdotdev/trigger.dev -->
<!-- draft-state: ready -->
# Upstream issue draft: triggerdotdev/trigger.dev

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/triggerdotdev/trigger.dev/issues/new
- **Stars:** 17051 · **Generated:** 2027-01-02T06:40:42.435Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "🛡️ E2E Tests: Webapp Auth (full)" workflow failing on main since 2026-11-28
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **🛡️ E2E Tests: Webapp Auth (full)** workflow (`.github/workflows/e2e-webapp-auth-full.yml`) on `main` has been failing since 2026-11-28. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/triggerdotdev/trigger.dev/actions/runs/53245358479 — dark (conclusion: `failure`), 2027-01-02 04:00 UTC
- Dark since: 2026-11-28 04:00 UTC (first run of the current streak)
- Job / step: `🛡️ E2E Auth Tests (full)` → `🛡️ Run Webapp Full Auth E2E Tests`
- Likely cause: {"traceId":"adad8174635c054d233649db7968da72","message":"api_auth.tenant_usage","spanId":"7fa49026680dd941","kind":0,"timestamp":1798862557063000,"duration":2.544,"attributes":{"forceRecording":true,"tenant_usage.organi…

<details><summary>End of the job log</summary>

```
{"traceId":"bc2d20f18fe95dd233a8140064b147b1","message":"api_auth.tenant_usage","spanId":"1e7d6f03dafb53fb","kind":0,"timestamp":1798862557063000,"duration":2.514,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"275c2d87557ea2d6bb890193a4ac7094","message":"api_auth.tenant_usage","spanId":"fddcf9551970a700","kind":0,"timestamp":1798862557063000,"duration":2.505,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"d188067ccb019d255d76248f9b2c841a","message":"api_auth.tenant_usage","spanId":"67f54cf1883fd696","kind":0,"timestamp":1798862557063000,"duration":2.495,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"1d6acb5ec81311dbed79ba7081c67349","message":"api_auth.tenant_usage","spanId":"8aa2b09938b2f652","kind":0,"timestamp":1798862557063000,"duration":2.565,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"d63303b5583df951b801586c48fd2b51","message":"api_auth.tenant_usage","spanId":"2a0f608d26a2751a","kind":0,"timestamp":1798862557063000,"duration":2.525,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"22c07d990401ce1edb8cd9fab72752d1","message":"api_auth.tenant_usage","spanId":"3b2fa59729b2fbd8","kind":0,"timestamp":1798862557063000,"duration":2.495,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"adad8174635c054d233649db7968da72","message":"api_auth.tenant_usage","spanId":"7fa49026680dd941","kind":0,"timestamp":1798862557063000,"duration":2.544,"attributes":{"forceRecording":true,"tenant_usage.organi…
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining trigger.dev!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
