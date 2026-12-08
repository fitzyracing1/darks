<!-- dark-draft: triggerdotdev/trigger.dev -->
<!-- draft-state: ready -->
# Upstream issue draft: triggerdotdev/trigger.dev

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/triggerdotdev/trigger.dev/issues/new
- **Stars:** 16919 · **Generated:** 2026-12-08T18:40:28.576Z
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

- Latest run on `main`: https://github.com/triggerdotdev/trigger.dev/actions/runs/47983195435 — dark (conclusion: `failure`), 2026-12-08 04:00 UTC
- Dark since: 2026-11-28 04:00 UTC (first run of the current streak)
- Job / step: `🛡️ E2E Auth Tests (full)` → `🛡️ Run Webapp Full Auth E2E Tests`
- Likely cause: Tests  4 failed | 289 passed (293)

<details><summary>End of the job log</summary>

```
{"traceId":"14a1b06499352ce029a54f483d1dfd1b","message":"api_auth.tenant_usage","spanId":"db2f21a4fdb528a6","kind":0,"timestamp":1796702596762000,"duration":6.532,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"d9a683aa0f1854af419b6f2ee91f6f4f","message":"api_auth.tenant_usage","spanId":"8de2b122815c825a","kind":0,"timestamp":1796702596762000,"duration":12.043,"attributes":{"forceRecording":true,"tenant_usage.organ…
{"traceId":"885359afde6beca68fb0cfb37769704d","message":"api_auth.tenant_usage","spanId":"5aada169056576b1","kind":0,"timestamp":1796702596762000,"duration":6.783,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"c1e90a18ac2698767baecc2ceb1fe079","message":"api_auth.tenant_usage","spanId":"ea73849956bd9732","kind":0,"timestamp":1796702596762000,"duration":6.192,"attributes":{"forceRecording":true,"tenant_usage.organi…
{"traceId":"229619b6baa8d36ba54eda7a7de8a2c4","message":"api_auth.tenant_usage","spanId":"d419d5f62df29c7b","kind":0,"timestamp":1796702596762000,"duration":5.39,"attributes":{"forceRecording":true,"tenant_usage.organiz…
{"traceId":"19e928da8b4b0060b88b4e54c6a99fea","message":"api_auth.tenant_usage","spanId":"d6525a76a2c445c8","kind":0,"timestamp":1796702596762000,"duration":5.43,"attributes":{"forceRecording":true,"tenant_usage.organiz…
{"traceId":"8954b578f35ffc41405a1a749d6d965c","message":"api_auth.tenant_usage","spanId":"6f819ed75ac2cdef","kind":0,"timestamp":1796702596762000,"duration":7.414,"attributes":{"forceRecording":true,"tenant_usage.organi…
##[error]Process completed with exit code 1.
```

</details>

### 🗺️ Observability Map (`.github/workflows/observability-map.yml`)

- Latest run on `main`: https://github.com/triggerdotdev/trigger.dev/actions/runs/47978150428 — dark (conclusion: `failure`), 2026-12-08 03:21 UTC
- Dark since: 2026-12-02 03:27 UTC (first run of the current streak)
- Job / step: `🧬 Mutation corpus` → `🧬 Run the corpus`
- Likely cause: AssertionError: expected 27.72826086956522 to be less than or equal to 27.63768116042029 (internal-packages/observability-map/src/mutationCorpus.test.ts:351)

<details><summary>End of the job log</summary>

```
    352|
    353|       // Per route, for the preserving half. The deleting half is exem…
⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯[1/2]⎯
 Test Files  1 failed (1)
      Tests  2 failed | 54 passed | 2 expected fail (58)
   Start at  03:22:08
   Duration  132.86s (transform 107ms, setup 0ms, import 247ms, tests 132.53s, environment 0ms)
##[error]AssertionError: expected 27.72826086956522 to be less than or equal to 27.63768116042029
```

</details>

### CodeQL (`.github/workflows/codeql.yml`)

- Latest run on `main`: https://github.com/triggerdotdev/trigger.dev/actions/runs/48127338670 — dark (conclusion: `cancelled`), 2026-12-08 18:12 UTC
- Dark since: 2026-12-08 18:00 UTC (first run of the current streak)
- Job / step: `Analyze (javascript-typescript)` → `Perform CodeQL Analysis`
- Likely cause: Canceling since a higher priority waiting request for CodeQL-refs/heads/main exists

<details><summary>End of the job log</summary>

```
Cleaning up existing TRAP files after import...
TRAP files cleaned up (2ms).
Cleaning up scratch directory...
Scratch directory cleaned up (0ms).
[command]/opt/hostedtoolcache/CodeQL/2.27.6/x64/codeql/codeql database bundle /home/runner/work/_temp/codeql_databases/javascript --output=/home/runner/work/_temp/codeql_databases/javascript.zip --name=javascript
Creating bundle metadata for /home/runner/work/_temp/codeql_databases/javascript...
Creating zip file at /home/runner/work/_temp/codeql_databases/javascript.zip.
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining trigger.dev!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
