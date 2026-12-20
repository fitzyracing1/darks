<!-- dark-draft: l0ng-ai/openidea -->
<!-- draft-state: ready -->
# Upstream issue draft: l0ng-ai/openidea

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/l0ng-ai/openidea/issues/new
- **Stars:** 15882 · **Generated:** 2026-12-20T18:37:50.633Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow getting cancelled on main since 2026-12-01
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been getting cancelled since 2026-12-01. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/l0ng-ai/openidea/actions/runs/50638230128 — dark (conclusion: `cancelled`), 2026-12-20 14:35 UTC
- Dark since: 2026-12-01 23:27 UTC (first run of the current streak)
- Job / step: `E2E (2/4)` → `Run pnpm e2e --shard=2/4`
- Likely cause: The job has exceeded the maximum execution time of 45m0s

<details><summary>End of the job log</summary>

```
  ✓  423 [chromium] › e2e/gitLogMultiRepoOperations.spec.ts:190:1 › Cherry-Pick records origins for the protected commits within a mixed repository selection (11.8s)
  ✓  424 [chromium] › e2e/gitLogMultiRepoOperations.spec.ts:214:3 › Cherry-Pick reports empty commits when the host selects skip (12.2s)
  ✓  425 [chromium] › e2e/gitLogMultiRepoOperations.spec.ts:214:3 › Cherry-Pick reports empty commits when the host selects createEmpty (12.1s)
  ✓  426 [chromium] › e2e/gitLogMultiRepoOperations.spec.ts:221:1 › Cancelling a mixed Cherry-Pick prevents the next repository from starting (12.1s)
  ✓  427 [chromium] › e2e/gitLogMultiRepoOperations.spec.ts:233:1 › A Cherry-Pick conflict reports partial progress and aborts only the affected repository (14.3s)
  ✓  428 [chromium] › e2e/gitLogScrollbar.spec.ts:79:1 › keeps the last Log mounted and prevents focus while another Git tab is shown (14.2s)
  ✓  429 [chromium] › e2e/gitLogScrollbar.spec.ts:108:1 › fits a wide graph and saved columns without horizontal scrolling (13.3s)
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining openidea!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
