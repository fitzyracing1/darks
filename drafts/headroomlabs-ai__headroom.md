<!-- dark-draft: headroomlabs-ai/headroom -->
<!-- draft-state: ready -->
# Upstream issue draft: headroomlabs-ai/headroom

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/headroomlabs-ai/headroom/issues/new
- **Stars:** 82088 · **Generated:** 2026-12-15T00:58:23.627Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Skipped: upstream already tracking

- Docker (`.github/workflows/docker.yml`): [issue #5129](https://github.com/headroomlabs-ai/headroom/issues/5129) "BUG Persistent Docker removal and Antigravity MCP unregistration report success after cleanup errors", [issue #5128](https://github.com/headroomlabs-ai/headroom/issues/5128) "BUG Docker launchers omit the host DO_NOT_TRACK setting when starting the proxy"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: "PR Governance" workflow getting cancelled on main since 2026-12-14
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **PR Governance** workflow (`.github/workflows/pr-health.yml`) on `main` has been getting cancelled since 2026-12-14. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/headroomlabs-ai/headroom/actions/runs/49310306094 — dark (conclusion: `cancelled`), 2026-12-14 14:33 UTC
- Dark since: 2026-12-14 14:33 UTC (first run of the current streak)
- Job / step: `label` → `Label open pull requests`
- Likely cause: The job has exceeded the maximum execution time of 10m0s

<details><summary>End of the job log</summary>

```
https://github.com/headroomlabs-ai/headroom/pull/5006
https://github.com/headroomlabs-ai/headroom/pull/5006
https://github.com/headroomlabs-ai/headroom/pull/5006
https://github.com/headroomlabs-ai/headroom/pull/5005
https://github.com/headroomlabs-ai/headroom/pull/5005
https://github.com/headroomlabs-ai/headroom/pull/5005
https://github.com/headroomlabs-ai/headroom/pull/5005
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining headroom!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
