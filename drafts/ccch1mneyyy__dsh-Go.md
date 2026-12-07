<!-- dark-draft: ccch1mneyyy/dsh-Go -->
<!-- draft-state: ready -->
# Upstream issue draft: ccch1mneyyy/dsh-Go

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/ccch1mneyyy/dsh-Go/issues/new
- **Stars:** 39792 · **Generated:** 2026-12-07T06:57:43.839Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow failing on main since 2026-12-07
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-12-07. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/ccch1mneyyy/dsh-Go/actions/runs/47755843779 — dark (conclusion: `failure`), 2026-12-07 05:22 UTC
- Dark since: 2026-12-07 05:22 UTC (first run of the current streak)
- Job / step: `Dart packages` → `Analyze and test the packages side by side`
- Likely cause: packages/dsh_client failed; its log is in the group above

<details><summary>End of the job log</summary>

```
Skip: set DSH_LIVE_URL to run live tests
⏭️ test/live_test.dart: live dsh web attachments: a staged file and an inline image come back on the user message (skipped)
Skip: set DSH_LIVE_URL to run live tests
⏭️ test/live_test.dart: live dsh web a text-only model refuses images with a reason; the same request goes through as a file (skipped)
Skip: set DSH_LIVE_URL to run live tests
⏭️ test/live_test.dart: live dsh web credentials set/describe/unset on a scratch ref (skipped)
Skip: set DSH_LIVE_URL to run live tests
##[error]2496 tests passed, 1 failed, 31 skipped.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining dsh-Go!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
