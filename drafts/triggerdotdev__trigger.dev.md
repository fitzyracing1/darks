<!-- dark-draft: triggerdotdev/trigger.dev -->
<!-- draft-state: ready -->
# Upstream issue draft: triggerdotdev/trigger.dev

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/triggerdotdev/trigger.dev/issues/new
- **Stars:** 16952 · **Generated:** 2026-12-15T06:52:27.288Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "🛡️ E2E Tests: Webapp Auth (full)" workflow failing on main since 2026-11-28
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **🛡️ E2E Tests: Webapp Auth (full)** workflow (`.github/workflows/e2e-webapp-auth-full.yml`) on `main` has been failing since 2026-11-28. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/triggerdotdev/trigger.dev/actions/runs/49459573632 — dark (conclusion: `failure`), 2026-12-15 04:00 UTC
- Dark since: 2026-11-28 04:00 UTC (first run of the current streak)
- Job / step: `🛡️ E2E Auth Tests (full)` → `🛡️ Run Webapp Full Auth E2E Tests`
- Likely cause: Tests  4 failed | 289 passed (293)

<details><summary>End of the job log</summary>

```
{"traceId":"238cd7d3ff25c9b95a7d530d01fdab49","message":"api_auth.tenant_usage","spanId":"ca6c27020062660e","kind":0,"timestamp":1797307418656000,"duration":3.86,"attributes":{"forceRecording":true,"tenant_usage.organiz…
{"traceId":"be90e6bf022a28b64a4ba5ed6cc84e49","message":"api_auth.tenant_usage","spanId":"06b89122e7b79aee","kind":0,"timestamp":1797307418656000,"duration":3.64,"attributes":{"forceRecording":true,"tenant_usage.organiz…
{"traceId":"14ae6936568d0abc301ab2e4596a447f","message":"api_auth.tenant_usage","spanId":"93927b921c334973","kind":0,"timestamp":1797307418656000,"duration":3.63,"attributes":{"forceRecording":true,"tenant_usage.organiz…
{"traceId":"b7d72c82c9dfb01f229e9cb9d457ae7e","message":"api_auth.tenant_usage","spanId":"875d4bb271d9a7e3","kind":0,"timestamp":1797307418656000,"duration":3.68,"attributes":{"forceRecording":true,"tenant_usage.organiz…
{"traceId":"0c8114d357193c240f53f6a9a6a463fd","message":"api_auth.tenant_usage","spanId":"2cbeb38b49bb68b0","kind":0,"timestamp":1797307418656000,"duration":3.62,"attributes":{"forceRecording":true,"tenant_usage.organiz…
{"traceId":"cb9852a8bfe4f47bdbdc2d5fab801d9f","message":"api_auth.tenant_usage","spanId":"d60fa51a49ef66c4","kind":0,"timestamp":1797307418656000,"duration":3.67,"attributes":{"forceRecording":true,"tenant_usage.organiz…
{"traceId":"65afd0ad78c1b275d56b12459850366b","message":"api_auth.tenant_usage","spanId":"9b7fabcfa87e63c8","kind":0,"timestamp":1797307418656000,"duration":3.63,"attributes":{"forceRecording":true,"tenant_usage.organiz…
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining trigger.dev!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
