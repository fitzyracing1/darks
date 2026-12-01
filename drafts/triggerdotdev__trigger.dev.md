<!-- dark-draft: triggerdotdev/trigger.dev -->
<!-- draft-state: ready -->
# Upstream issue draft: triggerdotdev/trigger.dev

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/triggerdotdev/trigger.dev/issues/new
- **Stars:** 16856 · **Generated:** 2026-12-01T07:00:37.107Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "🛡️ E2E Tests: Webapp Auth (full)" workflow failing on main since 2026-11-28
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **🛡️ E2E Tests: Webapp Auth (full)** workflow (`.github/workflows/e2e-webapp-auth-full.yml`) on `main` has been failing since 2026-11-28. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/triggerdotdev/trigger.dev/actions/runs/46572718626 — dark (conclusion: `failure`), 2026-12-01 04:01 UTC
- Dark since: 2026-11-28 04:00 UTC (first run of the current streak)
- Job / step: `🛡️ E2E Auth Tests (full)` → `🛡️ Run Webapp Full Auth E2E Tests`
- Likely cause: {"traceId":"6a460b1f004c3112345620bc5b3d26de","parentId":"4b29ac55a6ebd089","message":"enqueue","spanId":"cae2a0bb36a1fa26","kind":3,"timestamp":1796097811556000,"duration":599.819,"attributes":{"job_type":"expireRun","…

<details><summary>End of the job log</summary>

```
{"traceId":"b9e6c6043eb7265bd497b0a74bb87d43","message":"api_auth.tenant_usage","spanId":"11047bbcaac4e44d","kind":0,"timestamp":1796097813140000,"duration":3.316,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"36321a62ccf648ad5a859f4081c4022f","message":"api_auth.tenant_usage","spanId":"ab399868ac08f299","kind":0,"timestamp":1796097813140000,"duration":3.256,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"351884838d7c056f3f96250feb4ad8b3","message":"api_auth.tenant_usage","spanId":"7b36a5400f8347ea","kind":0,"timestamp":1796097813140000,"duration":3.337,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"9d8697824a796d15a96beefd5a718772","message":"api_auth.tenant_usage","spanId":"01b1efaa5d087f6f","kind":0,"timestamp":1796097813140000,"duration":3.306,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"ac18f7d4c5a636e38ca8e5caeed56b4f","message":"api_auth.tenant_usage","spanId":"5e226f5a1875e838","kind":0,"timestamp":1796097813140000,"duration":3.286,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"daf5d5d93a1f396df71b922f775a5574","message":"api_auth.tenant_usage","spanId":"607bfe04565071b1","kind":0,"timestamp":1796097813140000,"duration":3.306,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"b39088494dee1de182c342f93a5aedea","message":"api_auth.tenant_usage","spanId":"99da02330eabb5c0","kind":0,"timestamp":1796097813140000,"duration":3.376,"attributes":{"forceRecording":true,"tenant_usage.organi…
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining trigger.dev!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
