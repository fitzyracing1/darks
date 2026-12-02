<!-- dark-draft: triggerdotdev/trigger.dev -->
<!-- draft-state: ready -->
# Upstream issue draft: triggerdotdev/trigger.dev

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/triggerdotdev/trigger.dev/issues/new
- **Stars:** 16864 · **Generated:** 2026-12-02T12:54:34.382Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("🛡️ E2E Tests: Webapp Auth (full)", "🗺️ Observability Map")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### 🛡️ E2E Tests: Webapp Auth (full) (`.github/workflows/e2e-webapp-auth-full.yml`)

- Latest run on `main`: https://github.com/triggerdotdev/trigger.dev/actions/runs/46806796904 — dark (conclusion: `failure`), 2026-12-02 04:01 UTC
- Dark since: 2026-11-28 04:00 UTC (first run of the current streak)
- Job / step: `🛡️ E2E Auth Tests (full)` → `🛡️ Run Webapp Full Auth E2E Tests`
- Likely cause: {"traceId":"ad101ae30d2e7af8df9700ff78d5a954","message":"sessionsRepository.listSessions","spanId":"00c61248dc6ba977","kind":0,"timestamp":1796184253221000,"duration":2045.258,"attributes":{"repository.name":"clickhouse…

<details><summary>End of the job log</summary>

```
{"traceId":"8e434af1fa361955030cfeeecb671464","message":"api_auth.tenant_usage","spanId":"280f3611de8e3592","kind":0,"timestamp":1796184253689000,"duration":4.849,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"09302bf69b22f008352fa94e6aedc989","message":"api_auth.tenant_usage","spanId":"64195758964e0e72","kind":0,"timestamp":1796184253689000,"duration":4.157,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"5b984613684cd9231fa72458df83eb50","message":"api_auth.tenant_usage","spanId":"f00e055fa2252a71","kind":0,"timestamp":1796184253689000,"duration":3.998,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"4b1ae0ee7055e3e82c06242e552a7a12","message":"api_auth.tenant_usage","spanId":"f311d666cf34d5c7","kind":0,"timestamp":1796184253689000,"duration":3.817,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"6717e54e98142dd2cc8262670ad77ebc","message":"api_auth.tenant_usage","spanId":"d62dab5e1677012a","kind":0,"timestamp":1796184253689000,"duration":4.188,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"32c7ba32b9ad9e266c8f8dcf64aa4363","message":"api_auth.tenant_usage","spanId":"b3c5a2eb98124e42","kind":0,"timestamp":1796184253689000,"duration":4.058,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"6f0f90436c1de5c58209f50230a9d1bd","message":"api_auth.tenant_usage","spanId":"af293d4ee19fc054","kind":0,"timestamp":1796184253689000,"duration":4.649,"attributes":{"forceRecording":true,"tenant_usage.organi…
##[error]Process completed with exit code 1.
```

</details>

### 🗺️ Observability Map (`.github/workflows/observability-map.yml`)

- Latest run on `main`: https://github.com/triggerdotdev/trigger.dev/actions/runs/46802709521 — dark (conclusion: `failure`), 2026-12-02 03:27 UTC
- Dark since: 2026-12-02 03:27 UTC (first run of the current streak)
- Job / step: `🧬 Mutation corpus` → `🧬 Run the corpus`
- Likely cause: AssertionError: expected 26.95479204339964 to be less than or equal to 26.864376131198917 (internal-packages/observability-map/src/mutationCorpus.test.ts:351)

<details><summary>End of the job log</summary>

```
    352|
    353|       // Per route, for the preserving half. The deleting half is exem…
⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯[1/2]⎯
 Test Files  1 failed (1)
      Tests  2 failed | 54 passed | 2 expected fail (58)
   Start at  03:28:34
   Duration  135.82s (transform 111ms, setup 0ms, import 250ms, tests 135.49s, environment 0ms)
##[error]AssertionError: expected 26.95479204339964 to be less than or equal to 26.864376131198917
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining trigger.dev!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
