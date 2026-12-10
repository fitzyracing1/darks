<!-- dark-draft: anomalyco/rune -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/rune

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/rune/issues/new
- **Stars:** 10149 · **Generated:** 2026-12-10T06:53:06.895Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on dev ("www", "check", "ios")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### www (`.github/workflows/www.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/48489477321 — dark (conclusion: `cancelled`), 2026-12-10 06:42 UTC
- Dark since: 2026-12-08 22:17 UTC (first run of the current streak)
- Likely cause: run cancelled

### check (`.github/workflows/check.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/48489477299 — dark (conclusion: `cancelled`), 2026-12-10 06:42 UTC
- Dark since: 2026-12-10 06:10 UTC (first run of the current streak)
- Likely cause: run cancelled

### ios (`.github/workflows/ios.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/48489175391 — dark (conclusion: `cancelled`), 2026-12-10 06:39 UTC
- Dark since: 2026-12-10 06:39 UTC (first run of the current streak)
- Job / step: `ios` → `Test ios/RuneView Swift package (host unit tests)`
- Likely cause: Canceling since a higher priority waiting request for ios-refs/heads/dev exists

<details><summary>End of the job log</summary>

```
	 Executed 5 tests, with 0 failures (0 unexpected) in 0.003 (0.003) seconds
Test Suite 'All tests' passed at 2026-12-10 06:42:25.576.
	 Executed 5 tests, with 0 failures (0 unexpected) in 0.003 (0.005) seconds
◇ Test run started.
↳ Testing Library Version: 124.4
↳ Target Platform: arm64e-apple-macos14.0
✔ Test run with 0 tests passed after 0.001 seconds.
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rune!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
