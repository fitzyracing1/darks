<!-- dark-draft: triggerdotdev/trigger.dev -->
<!-- draft-state: ready -->
# Upstream issue draft: triggerdotdev/trigger.dev

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/triggerdotdev/trigger.dev/issues/new
- **Stars:** 16912 · **Generated:** 2026-12-07T18:41:48.851Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("🛡️ E2E Tests: Webapp Auth (full)", "🗺️ Observability Map", "CodeQL")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### 🛡️ E2E Tests: Webapp Auth (full) (`.github/workflows/e2e-webapp-auth-full.yml`)

- Latest run on `main`: https://github.com/triggerdotdev/trigger.dev/actions/runs/47746216948 — dark (conclusion: `failure`), 2026-12-07 04:00 UTC
- Dark since: 2026-11-28 04:00 UTC (first run of the current streak)
- Job / step: `🛡️ E2E Auth Tests (full)` → `🛡️ Run Webapp Full Auth E2E Tests`
- Likely cause: {"traceId":"5b20a09e8dae6cf1307d3fcde777f8b5","message":"ApiRunListPresenter.call","spanId":"ba6ccbddae188ae2","kind":1,"timestamp":1796616191227000,"duration":7211.092,"attributes":{"db.datasource":"control-plane-write…

<details><summary>End of the job log</summary>

```
{"traceId":"2bb427e00054e2310e905e4a1b29862b","message":"api_auth.tenant_usage","spanId":"e8f519f53372b7a4","kind":0,"timestamp":1796616192952000,"duration":4.148,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"34274b05327ccaa8fe42a5f06748fd56","message":"api_auth.tenant_usage","spanId":"e49fbfe25249ab5b","kind":0,"timestamp":1796616192952000,"duration":6.142,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"d3734861eee432cd0daba460d254ce62","message":"api_auth.tenant_usage","spanId":"b8f556435b262109","kind":0,"timestamp":1796616192952000,"duration":5.851,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"71d34831f2131b6e28dc9b56cef34028","message":"api_auth.tenant_usage","spanId":"5d82870434905376","kind":0,"timestamp":1796616192952000,"duration":8.526,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"335eb325347278fc443fe8861a1660d4","message":"api_auth.tenant_usage","spanId":"d8f1f27d797568de","kind":0,"timestamp":1796616192952000,"duration":6.883,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"d98656fedf6916ca8db837169646b389","message":"api_auth.tenant_usage","spanId":"c52c13366387f179","kind":0,"timestamp":1796616192952000,"duration":6.242,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"0104e33911ab4c30b5e35f4a7c9eb5b1","message":"api_auth.tenant_usage","spanId":"9526811d089b1017","kind":0,"timestamp":1796616192952000,"duration":6.112,"attributes":{"forceRecording":true,"tenant_usage.organi…
##[error]Process completed with exit code 1.
```

</details>

### 🗺️ Observability Map (`.github/workflows/observability-map.yml`)

- Latest run on `main`: https://github.com/triggerdotdev/trigger.dev/actions/runs/47742116052 — dark (conclusion: `failure`), 2026-12-07 03:24 UTC
- Dark since: 2026-12-02 03:27 UTC (first run of the current streak)
- Job / step: `🧬 Mutation corpus` → `🧬 Run the corpus`
- Likely cause: AssertionError: expected 27.465454545454545 to be less than or equal to 27.374545455545455 (internal-packages/observability-map/src/mutationCorpus.test.ts:351)

<details><summary>End of the job log</summary>

```
    352|
    353|       // Per route, for the preserving half. The deleting half is exem…
 Test Files  1 failed (1)
⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯[1/2]⎯
      Tests  2 failed | 54 passed | 2 expected fail (58)
   Start at  03:24:33
   Duration  142.93s (transform 110ms, setup 0ms, import 247ms, tests 142.59s, environment 0ms)
##[error]AssertionError: expected 27.465454545454545 to be less than or equal to 27.374545455545455
```

</details>

### CodeQL (`.github/workflows/codeql.yml`)

- Latest run on `main`: https://github.com/triggerdotdev/trigger.dev/actions/runs/47888531620 — dark (conclusion: `cancelled`), 2026-12-07 18:15 UTC
- Dark since: 2026-12-07 18:15 UTC (first run of the current streak)
- Job / step: `Analyze (javascript-typescript)` → `Perform CodeQL Analysis`
- Likely cause: Canceling since a higher priority waiting request for CodeQL-refs/heads/main exists

<details><summary>End of the job log</summary>

```
[2026-12-07 18:17:33] [build-stdout] Extracting /home/runner/work/trigger.dev/trigger.dev/apps/webapp/app/routes/resources.orgs.$organizationSlug.audit-log.summary.ts
[2026-12-07 18:17:33] [build-stdout] Done extracting /home/runner/work/trigger.dev/trigger.dev/apps/webapp/app/routes/resources.orgs.$organizationSlug.audit-log.summary.ts (6 ms)
[2026-12-07 18:17:33] [build-stdout] Extracting /home/runner/work/trigger.dev/trigger.dev/apps/webapp/app/routes/resources.orgs.$organizationSlug.projects.$projectParam.env.$envParam.alerts.analyze-query.ts
[2026-12-07 18:17:33] [build-stdout] Done extracting /home/runner/work/trigger.dev/trigger.dev/apps/webapp/app/routes/resources.orgs.$organizationSlug.projects.$projectParam.env.$envParam.alerts.analyze-query.ts (6 ms)
[2026-12-07 18:17:33] [build-stdout] Extracting /home/runner/work/trigger.dev/trigger.dev/apps/webapp/app/routes/resources.orgs.$organizationSlug.projects.$projectParam.env.$envParam.alerts.error-groups.ts
[2026-12-07 18:17:33] [build-stdout] Done extracting /home/runner/work/trigger.dev/trigger.dev/apps/webapp/app/routes/resources.orgs.$organizationSlug.projects.$projectParam.env.$envParam.alerts.error-groups.ts (9 ms)
[2026-12-07 18:17:33] [build-stdout] Extracting /home/runner/work/trigger.dev/trigger.dev/apps/webapp/app/routes/resources.orgs.$organizationSlug.projects.$projectParam.env.$envParam.alerts.preview-query.ts
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining trigger.dev!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
