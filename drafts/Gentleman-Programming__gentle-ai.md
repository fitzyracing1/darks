<!-- dark-draft: Gentleman-Programming/gentle-ai -->
<!-- draft-state: ready -->
# Upstream issue draft: Gentleman-Programming/gentle-ai

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/Gentleman-Programming/gentle-ai/issues/new
- **Stars:** 9913 · **Generated:** 2026-12-10T12:49:41.247Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow failing on main since 2026-12-10
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-12-10. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/Gentleman-Programming/gentle-ai/actions/runs/48461029180 — dark (conclusion: `failure`), 2026-12-10 03:00 UTC
- Dark since: 2026-12-10 03:00 UTC (first run of the current streak)
- Job / step: `Unit Tests (other packages)` → `Run unit tests outside internal/cli`
- Likely cause: FAIL

<details><summary>End of the job log</summary>

```
ok  	github.com/gentleman-programming/gentle-ai/v5/internal/update/upgrade	1.836s
ok  	github.com/gentleman-programming/gentle-ai/v5/internal/verify	0.003s
ok  	github.com/gentleman-programming/gentle-ai/v5/internal/versions	0.003s
ok  	github.com/gentleman-programming/gentle-ai/v5/scripts	0.248s
ok  	github.com/gentleman-programming/gentle-ai/v5/scripts/crosslane	0.904s
?   	github.com/gentleman-programming/gentle-ai/v5/scripts/gen-sdd-agent-digests	[no test files]
FAIL
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining gentle-ai!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
