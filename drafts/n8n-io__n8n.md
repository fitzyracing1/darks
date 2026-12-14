<!-- dark-draft: n8n-io/n8n -->
<!-- draft-state: ready -->
# Upstream issue draft: n8n-io/n8n

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/n8n-io/n8n/issues/new
- **Stars:** 214077 · **Generated:** 2026-12-14T07:03:35.058Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** latest run was skipped, not failed — probably not worth filing
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 5 workflows dark on master ("Security: Sync from Public", "Test: E2E Infrastructure", "Security: Sync Bundle Branches", +2 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `master` have been dark recently. Details below, in case they're useful:

### Security: Sync from Public (`.github/workflows/sec-sync-public-to-private.yml`)

- Latest run on `master`: https://github.com/n8n-io/n8n/actions/runs/49227772994 — dark (conclusion: `skipped`), 2026-12-14 06:32 UTC
- Dark since: 2026-10-13 15:19 UTC (first run of the current streak)
- Likely cause: run skipped

### Test: E2E Infrastructure (`.github/workflows/test-e2e-infrastructure-reusable.yml`)

- Latest run on `master`: https://github.com/n8n-io/n8n/actions/runs/49195776985 — dark (conclusion: `failure`), 2026-12-14 02:03 UTC
- Dark since: 2026-12-14 02:03 UTC (first run of the current streak)
- Job / step: `kafka / Shard 2` → `Run Tests`
- Likely cause: × "pnpm recursive run" failed in /home/runner/_work/n8n/n8n/packages/

<details><summary>End of the job log</summary>

```
│ Profile  │ complete │ exec/s │     p50 │     p99 │ errors │ ev lag │ CPU │   RAM │ PG CPU │ pg tx/s │
├──────────┼──────────┼────────┼─────────┼─────────┼────────┼────────┼─────┼───────┼────────┼─────────┤
│ v2 eager │   100.0% │  106.2 │ 33781ms │ 34234ms │      0 │    1ms │ 57% │ 767MB │    23% │     400 │
[ELIFECYCLE] Command failed with exit code 1.
Error: ERR_PNPM_RECURSIVE_RUN_FIRST_FAIL
  × "pnpm recursive run" failed in /home/runner/_work/n8n/n8n/packages/
  │ quality/testing/playwright
##[error]Process completed with exit code 1.
```

</details>

### Security: Sync Bundle Branches (`.github/workflows/sec-sync-bundle-branches.yml`)

- Latest run on `master`: https://github.com/n8n-io/n8n/actions/runs/49204009429 — dark (conclusion: `skipped`), 2026-12-14 03:15 UTC
- Dark since: 2026-12-14 03:15 UTC (first run of the current streak)
- Likely cause: run skipped

### Test: Benchmark Nightly (`.github/workflows/test-benchmark-nightly.yml`)

- Latest run on `master`: https://github.com/n8n-io/n8n/actions/runs/49207067736 — dark (conclusion: `cancelled`), 2026-12-14 03:41 UTC
- Dark since: 2026-12-14 03:41 UTC (first run of the current streak)
- Likely cause: run cancelled

### CI: Backend docs (`.github/workflows/ci-docs-backend.yml`)

- Latest run on `master`: https://github.com/n8n-io/n8n/actions/runs/49224495441 — dark (conclusion: `failure`), 2026-12-14 06:06 UTC
- Dark since: 2026-12-14 06:06 UTC (first run of the current streak)
- Job / step: `Lychee` → `Run lycheeverse/lychee-action@e7477775783ea5526144ba13e8db5eec57747ce8`
- Likely cause: * [504] <https://n8nio.sentry.io/issues/?groupStatsPeriod=auto&project=4503924908883968&query=is%3Aunresolved%20server_name%3An8n-internal-instance-stage&referrer=issue-list&sort=date&statsPeriod=14d> (at 41:622) | Reje…

<details><summary>End of the job log</summary>

```
* https://grafmon.app.n8n.cloud/ --[302]--> https://grafmon.app.n8n.cloud/login
* https://grafmon.app.n8n.cloud/d/load-internal/n8n-staging-internal-c2b7-instance-load?orgId=1&from=now-6h&to=now&timezone=browser&var-datasource=ea3389f8-972a-4261-93f7-7c911602172d&var-topk=5&refresh=30s --[302]--> h…
* https://grafmon.app.n8n.cloud/d/pgss-internal/n8n-staging-internal-c2b7-postgres-performance?orgId=1&from=now-6h&to=now&timezone=browser&var-datasource=ea3389f8-972a-4261-93f7-7c911602172d&var-topk=5&refresh=30s --[30…
* https://n8nio.sentry.io/issues/?groupStatsPeriod=auto&project=4503924908883968&query=is%3Aunresolved%20server_name%3An8n-internal-instance-stage&referrer=issue-list&sort=date&statsPeriod=14d --[302]--> https://n8nio.s…
### Redirects in docs/backend/how-to/write-a-database-migration.md
* https://github.com/orgs/n8n-io/teams/migrations-review --[302]--> https://github.com/login?return_to=https%3A%2F%2Fgithub.com%2Forgs%2Fn8n-io%2Fteams%2Fmigrations-review
##[notice]Summary report available at: https://github.com/n8n-io/n8n/actions/runs/49224495441#summary-151433527955
##[error]Process completed with exit code 2.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining n8n!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
