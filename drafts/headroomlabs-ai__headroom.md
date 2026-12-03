<!-- dark-draft: headroomlabs-ai/headroom -->
<!-- draft-state: ready -->
# Upstream issue draft: headroomlabs-ai/headroom

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/headroomlabs-ai/headroom/issues/new
- **Stars:** 81447 · **Generated:** 2026-12-03T18:47:38.098Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Skipped: upstream already tracking

- rust (`.github/workflows/rust.yml`): [issue #5087](https://github.com/headroomlabs-ai/headroom/issues/5087) "BUG CodeAwareCompressor: exported JS/TS classes skip the class path, so their methods are never compressed (Python and Rust)", [issue #4912](https://github.com/headroomlabs-ai/headroom/issues/4912) "BUG ANSI-colored logs (Rust tracing-subscriber) are routed as grep output and the log compressor drops every ERROR line"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: "PR Governance" workflow getting cancelled on main since 2026-11-25
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **PR Governance** workflow (`.github/workflows/pr-health.yml`) on `main` has been getting cancelled since 2026-11-25. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/headroomlabs-ai/headroom/actions/runs/47128270069 — dark (conclusion: `cancelled`), 2026-12-03 14:34 UTC
- Dark since: 2026-11-25 14:27 UTC (first run of the current streak)
- Job / step: `label` → `Label open pull requests`
- Likely cause: The job has exceeded the maximum execution time of 10m0s

<details><summary>End of the job log</summary>

```
https://github.com/headroomlabs-ai/headroom/pull/5082
https://github.com/headroomlabs-ai/headroom/pull/5082
https://github.com/headroomlabs-ai/headroom/pull/5082
https://github.com/headroomlabs-ai/headroom/pull/5078
https://github.com/headroomlabs-ai/headroom/pull/5078
https://github.com/headroomlabs-ai/headroom/pull/5078
https://github.com/headroomlabs-ai/headroom/pull/5078
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining headroom!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
