<!-- dark-draft: prisma/prisma-cli -->
<!-- draft-state: ready -->
# Upstream issue draft: prisma/prisma-cli

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/prisma/prisma-cli/issues/new
- **Stars:** 26 · **Generated:** 2026-12-12T06:49:45.236Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("Publish to npm", "End-to-end (real API)")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Publish to npm (`.github/workflows/publish.yml`)

- Latest run on `main`: https://github.com/prisma/prisma-cli/actions/runs/48855687994 — dark (conclusion: `failure`), 2026-12-11 19:12 UTC
- Dark since: 2026-11-27 08:09 UTC (first run of the current streak)
- Job / step: `Publish the dev build` → `Stamp the dev version`
- Likely cause: This error happened while installing a direct dependency of /home/runner/work/prisma-cli/prisma-cli/packages/cli

<details><summary>End of the job log</summary>

```
[ERR_PNPM_NO_MATCHING_VERSION] No matching version found for @prisma/composer-prisma-cloud@0.43.0-dev.1 while fetching it from https://registry.npmjs.org/
This error happened while installing a direct dependency of /home/runner/work/prisma-cli/prisma-cli/packages/cli
The latest release of @prisma/composer-prisma-cloud is "0.43.0".
Other releases are:
  * dev: 0.42.0-dev.4
  * next: 0.43.0
If you need the full list of all 304 published versions run "pnpm view @prisma/composer-prisma-cloud versions".
##[error]Process completed with exit code 1.
```

</details>

### End-to-end (real API) (`.github/workflows/test-e2e.yml`)

- Latest run on `main`: https://github.com/prisma/prisma-cli/actions/runs/48855688104 — dark (conclusion: `failure`), 2026-12-11 19:12 UTC
- Dark since: 2026-12-11 19:12 UTC (first run of the current streak)
- Job / step: `e2e` → `Run the real-API end-to-end suite`
- Likely cause: AssertionError: expected 'stopping' to be 'running' // Object.is equality (packages/cli/e2e/service-version.e2e.ts:73)

<details><summary>End of the job log</summary>

```
     74|   });
     75| });
⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯[2/2]⎯
 Test Files  2 failed | 12 passed (14)
      Tests  1 failed | 68 passed | 11 skipped (80)
   Start at  19:13:14
   Duration  145.73s (transform 293ms, setup 0ms, import 817ms, tests 143.15s, environment 2ms)
##[error]Error: POST /v1/databases: HTTP 500 {"error":{"code":"internal-server-error","message":"Internal Server Error","hint":"Retry after a short delay. If the problem persists, contact support."}}
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining prisma-cli!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
