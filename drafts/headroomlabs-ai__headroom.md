<!-- dark-draft: headroomlabs-ai/headroom -->
<!-- draft-state: ready -->
# Upstream issue draft: headroomlabs-ai/headroom

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/headroomlabs-ai/headroom/issues/new
- **Stars:** 81256 · **Generated:** 2026-12-01T18:49:02.622Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("PR Governance", "Stale Triage")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### PR Governance (`.github/workflows/pr-health.yml`)

- Latest run on `main`: https://github.com/headroomlabs-ai/headroom/actions/runs/46668489348 — dark (conclusion: `cancelled`), 2026-12-01 14:32 UTC
- Dark since: 2026-11-25 14:27 UTC (first run of the current streak)
- Job / step: `label` → `Label open pull requests`
- Likely cause: The job has exceeded the maximum execution time of 10m0s

<details><summary>End of the job log</summary>

```
https://github.com/headroomlabs-ai/headroom/pull/5002
https://github.com/headroomlabs-ai/headroom/pull/5002
https://github.com/headroomlabs-ai/headroom/pull/4999
https://github.com/headroomlabs-ai/headroom/pull/4999
https://github.com/headroomlabs-ai/headroom/pull/4999
https://github.com/headroomlabs-ai/headroom/pull/4999
https://github.com/headroomlabs-ai/headroom/pull/4997
##[error]The operation was canceled.
```

</details>

### Stale Triage (`.github/workflows/stale.yml`)

- Latest run on `main`: https://github.com/headroomlabs-ai/headroom/actions/runs/46678966181 — dark (conclusion: `failure`), 2026-12-01 15:25 UTC
- Dark since: 2026-12-01 15:25 UTC (first run of the current streak)
- Job / step: `stale` → `Ensure stale label exists`
- Likely cause: HTTP 500 (https://api.github.com/repos/headroomlabs-ai/headroom/labels/status:%20stale)

<details><summary>End of the job log</summary>

```
Cache mode: write
Prepare workflow directory
Prepare all required actions
Getting action download info
Download action repository 'actions/stale@4391f3da665fdf50b6810c1a66712fb9ba21aa93' (SHA:4391f3da665fdf50b6810c1a66712fb9ba21aa93)
Complete job name: stale
HTTP 500 (https://api.github.com/repos/headroomlabs-ai/headroom/labels/status:%20stale)
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining headroom!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
