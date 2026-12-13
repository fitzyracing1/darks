<!-- dark-draft: l0ng-ai/openidea -->
<!-- draft-state: ready -->
# Upstream issue draft: l0ng-ai/openidea

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/l0ng-ai/openidea/issues/new
- **Stars:** 14260 · **Generated:** 2026-12-13T06:48:57.839Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow getting cancelled on main since 2026-12-01
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been getting cancelled since 2026-12-01. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/l0ng-ai/openidea/actions/runs/49061528504 — dark (conclusion: `cancelled`), 2026-12-13 03:26 UTC
- Dark since: 2026-12-01 23:27 UTC (first run of the current streak)
- Job / step: `E2E (1/4)` → `Run pnpm e2e --shard=1/4`
- Likely cause: The job has exceeded the maximum execution time of 45m0s

<details><summary>End of the job log</summary>

```
    test-results/backgroundImage-the-backgr-c1977-text-and-tool-window-labels-webkit/trace.zip
    Usage:
        pnpm exec playwright show-trace test-results/backgroundImage-the-backgr-c1977-text-and-tool-window-labels-webkit/trace.zip
    ────────────────────────────────────────────────────────────────────────────────────────────────
  1 flaky
    [webkit] › e2e/backgroundImage.spec.ts:37:1 › the background image stays behind editor text and tool window labels
  393 passed (44.0m)
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining openidea!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
