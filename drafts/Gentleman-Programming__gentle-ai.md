<!-- dark-draft: Gentleman-Programming/gentle-ai -->
<!-- draft-state: ready -->
# Upstream issue draft: Gentleman-Programming/gentle-ai

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/Gentleman-Programming/gentle-ai/issues/new
- **Stars:** 10082 · **Generated:** 2026-12-22T18:36:40.640Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("CI", "Windows Full Suite")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/Gentleman-Programming/gentle-ai/actions/runs/51124208067 — dark (conclusion: `failure`), 2026-12-22 17:32 UTC
- Dark since: 2026-12-22 17:32 UTC (first run of the current streak)
- Job / step: `Organic Runtime E2E (windows-latest)` → `Run organic journeys`
- Likely cause: FAIL

<details><summary>End of the job log</summary>

```
    --- PASS: TestOrganicReviewTierIsSelectedByEvidenceNotSize/tier_1_ordinary_source (19.49s)
    --- FAIL: TestOrganicReviewTierIsSelectedByEvidenceNotSize/tier_2_shell_process_source (24.63s)
    --- FAIL: TestOrganicReviewTierIsSelectedByEvidenceNotSize/tier_2_authorization_hot_path (23.44s)
    --- FAIL: TestOrganicReviewTierIsSelectedByEvidenceNotSize/tier_0_large_passive_documentation (6.07s)
FAIL
FAIL	github.com/gentleman-programming/gentle-ai/v5/e2e/organicruntime	580.879s
FAIL
##[error]Process completed with exit code 1.
```

</details>

### Windows Full Suite (`.github/workflows/windows-full-suite.yml`)

- Latest run on `main`: https://github.com/Gentleman-Programming/gentle-ai/actions/runs/51124208143 — dark (conclusion: `failure`), 2026-12-22 17:32 UTC
- Dark since: 2026-12-22 17:32 UTC (first run of the current streak)
- Job / step: `Windows Full Suite (rest)` → `Run shard`
- Likely cause: FAIL

<details><summary>End of the job log</summary>

```
ok  	github.com/gentleman-programming/gentle-ai/v5/internal/update/upgrade	5.436s
ok  	github.com/gentleman-programming/gentle-ai/v5/internal/verify	0.047s
ok  	github.com/gentleman-programming/gentle-ai/v5/internal/versions	0.020s
?   	github.com/gentleman-programming/gentle-ai/v5/scripts	[no test files]
ok  	github.com/gentleman-programming/gentle-ai/v5/scripts/crosslane	1.610s
?   	github.com/gentleman-programming/gentle-ai/v5/scripts/gen-sdd-agent-digests	[no test files]
FAIL
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining gentle-ai!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
