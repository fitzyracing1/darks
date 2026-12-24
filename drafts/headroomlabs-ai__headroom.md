<!-- dark-draft: headroomlabs-ai/headroom -->
<!-- draft-state: ready -->
# Upstream issue draft: headroomlabs-ai/headroom

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/headroomlabs-ai/headroom/issues/new
- **Stars:** 82528 · **Generated:** 2026-12-24T06:43:42.451Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Skipped: upstream already tracking

- Security (`.github/workflows/security.yml`): [issue #5272](https://github.com/headroomlabs-ai/headroom/issues/5272) "Security Scan findings: 65 critical / 109 high / 10 medium / 2 secrets", [issue #4783](https://github.com/headroomlabs-ai/headroom/issues/4783) "BUG Several security-related tests cannot catch the defect they describe (loopback gating, rate-limit key, bypass header, CORS, upstream sweep, trust_remote_code scan, live marker)"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: "PR Governance" workflow getting cancelled on main since 2026-12-21
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **PR Governance** workflow (`.github/workflows/pr-health.yml`) on `main` has been getting cancelled since 2026-12-21. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/headroomlabs-ai/headroom/actions/runs/51356040452 — dark (conclusion: `cancelled`), 2026-12-23 14:27 UTC
- Dark since: 2026-12-21 14:27 UTC (first run of the current streak)
- Job / step: `label` → `Label open pull requests`
- Likely cause: The job has exceeded the maximum execution time of 10m0s

<details><summary>End of the job log</summary>

```
https://github.com/headroomlabs-ai/headroom/pull/5278
https://github.com/headroomlabs-ai/headroom/pull/5278
https://github.com/headroomlabs-ai/headroom/pull/5278
https://github.com/headroomlabs-ai/headroom/pull/5278
https://github.com/headroomlabs-ai/headroom/pull/5271
https://github.com/headroomlabs-ai/headroom/pull/5271
https://github.com/headroomlabs-ai/headroom/pull/5271
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining headroom!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
