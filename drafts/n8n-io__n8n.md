<!-- dark-draft: n8n-io/n8n -->
<!-- draft-state: ready -->
# Upstream issue draft: n8n-io/n8n

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/n8n-io/n8n/issues/new
- **Stars:** 213593 · **Generated:** 2026-12-10T01:02:44.760Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** latest run was skipped, not failed — probably not worth filing

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on master ("Security: Sync from Public", "CI: Master (Build, Test, Lint)")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `master` have been dark recently. Details below, in case they're useful:

### Security: Sync from Public (`.github/workflows/sec-sync-public-to-private.yml`)

- Latest run on `master`: https://github.com/n8n-io/n8n/actions/runs/48440762251 — dark (conclusion: `skipped`), 2026-12-10 00:33 UTC
- Dark since: 2026-10-13 15:19 UTC (first run of the current streak)
- Likely cause: run skipped

### CI: Master (Build, Test, Lint) (`.github/workflows/ci-master.yml`)

- Latest run on `master`: https://github.com/n8n-io/n8n/actions/runs/48390384727 — dark (conclusion: `failure`), 2026-12-09 19:49 UTC
- Dark since: 2026-12-09 19:49 UTC (first run of the current streak)
- Job / step: `Unit tests / Nodes Unit Tests` → `Test Nodes`
- Likely cause: command (/home/runner/_work/n8n/n8n/packages/nodes-base) /usr/local/bin/pnpm run test exited (134)

<details><summary>End of the job log</summary>

```
 ✓ nodes/Salesforce/__test__/Salesforce.node.test.ts (171 tests) 135ms
 ✓ nodes/Microsoft/Teams/test/trigger/utiles-trigger.test.ts (206 tests) 79ms
 ✓ nodes/Oracle/Sql/test/operations.test.ts (117 tests) 64ms
 ✓ nodes/Microsoft/Teams/test/trigger/MicrosoftTeamTrigger.test.ts (117 tests) 116ms
 ✓ nodes/Git/test/Git.node.test.ts (167 tests) 188ms
 ✓ nodes/Postgres/test/v2/operations.test.ts (125 tests) 33ms
 ✓ nodes/HttpRequest/test/node/HttpRequestV3.test.ts (99 tests) 99ms
##[error]command (/home/runner/_work/n8n/n8n/packages/nodes-base) /usr/local/bin/pnpm run test exited (134)
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining n8n!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
