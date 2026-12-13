<!-- dark-draft: Gentleman-Programming/gentle-ai -->
<!-- draft-state: ready -->
# Upstream issue draft: Gentleman-Programming/gentle-ai

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/Gentleman-Programming/gentle-ai/issues/new
- **Stars:** 9966 · **Generated:** 2026-12-13T12:43:40.955Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow failing on main since 2026-12-12
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-12-12. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/Gentleman-Programming/gentle-ai/actions/runs/49059288685 — dark (conclusion: `failure`), 2026-12-13 03:00 UTC
- Dark since: 2026-12-12 03:00 UTC (first run of the current streak)
- Job / step: `Organic Runtime E2E (windows-latest)` → `Run organic journeys`
- Likely cause: FAIL

<details><summary>End of the job log</summary>

```
    --- PASS: TestOrganicReviewTierIsSelectedByEvidenceNotSize/tier_2_authorization_hot_path (33.85s)
--- PASS: TestOrganicImplementationRoutesReachDelivery (0.03s)
    --- PASS: TestOrganicImplementationRoutesReachDelivery/delegated_direct (15.73s)
    --- PASS: TestOrganicImplementationRoutesReachDelivery/direct_inline (15.74s)
FAIL
FAIL	github.com/gentleman-programming/gentle-ai/v5/e2e/organicruntime	571.986s
FAIL
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining gentle-ai!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
