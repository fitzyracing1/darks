<!-- dark-draft: homarr-labs/dashboard-icons -->
<!-- draft-state: ready -->
# Upstream issue draft: homarr-labs/dashboard-icons

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/homarr-labs/dashboard-icons/issues/new
- **Stars:** 9182 · **Generated:** 2026-11-29T06:44:09.141Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("Sync selfh.st icons", "Sync LobeHub icons")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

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
