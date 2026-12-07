<!-- dark-draft: 4lwayz/portwatch-vi -->
<!-- draft-state: ready -->
# Upstream issue draft: 4lwayz/portwatch-vi

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/4lwayz/portwatch-vi/issues/new
- **Stars:** 8791 · **Generated:** 2026-12-07T18:41:48.851Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: "Lab scoring" workflow getting cancelled on main since 2026-12-07
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Lab scoring** workflow (`.github/workflows/lab.yml`) on `main` has been getting cancelled since 2026-12-07. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/4lwayz/portwatch-vi/actions/runs/47883369230 — dark (conclusion: `cancelled`), 2026-12-07 17:49 UTC
- Dark since: 2026-12-07 09:35 UTC (first run of the current streak)
- Job / step: `levels` → `Send levels and points back to the Lab`
- Likely cause: The job has exceeded the maximum execution time of 40m0s

<details><summary>End of the job log</summary>

```
Redirecting to blob download url: https://productionresultssa18.blob.core.windows.net/actions-results/4da140d0-4caf-8f78-be70-a406f450dc40/workflow-job-run-52ab1517-aec8-5ff4-980a-576db600a451/artifacts/9ec8e078525c0cdb…
(node:2209) [DEP0005] DeprecationWarning: Buffer() is deprecated due to security and usability issues. Please use the Buffer.alloc(), Buffer.allocUnsafe(), or Buffer.from() methods instead.
Starting download of artifact to: /home/runner/work/portwatch-vi/portwatch-vi
SHA256 digest of downloaded artifact is b47f722db6d9041cd7bbe0f1da22e380397ac9b2ae52a61ac640a71f3416a2b2
Artifact download completed successfully.
Total of 1 artifact(s) downloaded
Download artifact has finished successfully
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining portwatch-vi!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
