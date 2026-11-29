<!-- dark-draft: triggerdotdev/trigger.dev -->
<!-- draft-state: ready -->
# Upstream issue draft: triggerdotdev/trigger.dev

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/triggerdotdev/trigger.dev/issues/new
- **Stars:** 16844 · **Generated:** 2026-11-29T12:39:53.262Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "🛡️ E2E Tests: Webapp Auth (full)" workflow failing on main since 2026-11-28
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **🛡️ E2E Tests: Webapp Auth (full)** workflow (`.github/workflows/e2e-webapp-auth-full.yml`) on `main` has been failing since 2026-11-28. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/triggerdotdev/trigger.dev/actions/runs/46222887738 — dark (conclusion: `failure`), 2026-11-29 04:00 UTC
- Dark since: 2026-11-28 04:00 UTC (first run of the current streak)
- Job / step: `🛡️ E2E Auth Tests (full)` → `🛡️ Run Webapp Full Auth E2E Tests`
- Likely cause: {"traceId":"b4b1c649bf61592bb9673f65b6479160","parentId":"0e2ea3c99e4d24d1","message":"enqueue","spanId":"b25bf78a509dae1d","kind":3,"timestamp":1795925028351000,"duration":218.282,"attributes":{"job_type":"tryCompleteB…

<details><summary>End of the job log</summary>

```
{"traceId":"ae3dc6af1ad56d160a89777c96b80d0d","message":"api_auth.tenant_usage","spanId":"c62540e03f9a85f1","kind":0,"timestamp":1795925029699000,"duration":6.763,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"bde8cd0fbbc7e85ea2f5c149af179d6c","message":"api_auth.tenant_usage","spanId":"1345ff1e295a2159","kind":0,"timestamp":1795925029699000,"duration":6.853,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"f9a66af11ef1b7abccb9fe572e0e0bf8","message":"api_auth.tenant_usage","spanId":"b3dd097c32d4065c","kind":0,"timestamp":1795925029699000,"duration":6.542,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"743e32183fb61e54218e42d4cb23f5aa","message":"api_auth.tenant_usage","spanId":"19d501f661ae26ac","kind":0,"timestamp":1795925029699000,"duration":6.863,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"9b9f24cffb2e11aa6d3aa81bd2a60889","message":"api_auth.tenant_usage","spanId":"49cdd746b595886e","kind":0,"timestamp":1795925029699000,"duration":6.602,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"e4adcb1d0c4d871bd755947f93055890","message":"api_auth.tenant_usage","spanId":"0f0173616572c371","kind":0,"timestamp":1795925029699000,"duration":6.693,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"a0fed1516ab08043738e397354ab069b","message":"api_auth.tenant_usage","spanId":"e3f7774febb1a136","kind":0,"timestamp":1795925029699000,"duration":7.033,"attributes":{"forceRecording":true,"tenant_usage.organi…
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining trigger.dev!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
