<!-- dark-draft: homarr-labs/dashboard-icons -->
<!-- draft-state: ready -->
# Upstream issue draft: homarr-labs/dashboard-icons

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/homarr-labs/dashboard-icons/issues/new
- **Stars:** 9181 · **Generated:** 2026-11-28T18:36:47.612Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("Main CI", "Sync selfh.st icons", "Sync LobeHub icons")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Main CI (`.github/workflows/docker.yml`)

- Latest run on `main`: https://github.com/homarr-labs/dashboard-icons/actions/runs/45614185609 — dark (conclusion: `failure`), 2026-11-25 12:29 UTC
- Dark since: 2026-11-25 12:24 UTC (first run of the current streak)
- Job / step: `build-and-push` → `Deploy PocketBase and wait for migrations`
- Likely cause: Deployment incomplete. Check backend startup/schema verification before retrying the frontend rollout.

<details><summary>End of the job log</summary>

```
file:///home/runner/work/dashboard-icons/dashboard-icons/web/scripts/deploy-pocketbase.mjs:96
			if (consecutiveFailures >= 3) throw new Error("Deployment status could not be confirmed after 3 consecutive failures; inspect Dokploy")
			                                    ^
Error: Deployment status could not be confirmed after 3 consecutive failures; inspect Dokploy
    at file:///home/runner/work/dashboard-icons/dashboard-icons/web/scripts/deploy-pocketbase.mjs:96:40
    at process.processTicksAndRejections (node:internal/process/task_queues:104:5)
Node.js v24.22.3
##[error]Process completed with exit code 1.
```

</details>

### Sync selfh.st icons (`.github/workflows/sync-selfhst.yml`)

- Latest run on `main`: https://github.com/homarr-labs/dashboard-icons/actions/runs/46151364317 — dark (conclusion: `failure`), 2026-11-28 13:47 UTC
- Dark since: 2026-11-28 13:47 UTC (first run of the current streak)
- Job / step: `sync` → `Import external icons`
- Likely cause: originalError: {

<details><summary>End of the job log</summary>

```
},
      cause: {
  url: "***/api/collections/_superusers/auth-with-password",
  status: 502,
  data: [Object ...],
},
      at <anonymous> (/home/runner/work/dashboard-icons/dashboard-icons/web/node_modules/pocketbase/dist/pocketbase.es.mjs:1:37884)
##[error]Process completed with exit code 1.
```

</details>

### Sync LobeHub icons (`.github/workflows/sync-lobehub.yml`)

- Latest run on `main`: https://github.com/homarr-labs/dashboard-icons/actions/runs/46155962966 — dark (conclusion: `failure`), 2026-11-28 14:41 UTC
- Dark since: 2026-11-28 14:41 UTC (first run of the current streak)
- Job / step: `sync` → `Import external icons`
- Likely cause: originalError: {

<details><summary>End of the job log</summary>

```
},
      cause: {
  url: "***/api/collections/_superusers/auth-with-password",
  status: 502,
  data: [Object ...],
},
      at <anonymous> (/home/runner/work/dashboard-icons/dashboard-icons/web/node_modules/pocketbase/dist/pocketbase.es.mjs:1:37884)
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining dashboard-icons!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
