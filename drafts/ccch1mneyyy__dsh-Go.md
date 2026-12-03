<!-- dark-draft: ccch1mneyyy/dsh-Go -->
<!-- draft-state: ready -->
# Upstream issue draft: ccch1mneyyy/dsh-Go

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/ccch1mneyyy/dsh-Go/issues/new
- **Stars:** 36976 · **Generated:** 2026-12-03T01:11:12.118Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: "iOS compile" workflow getting cancelled on main since 2026-11-30
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **iOS compile** workflow (`.github/workflows/ios-compile.yml`) on `main` has been getting cancelled since 2026-11-30. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/ccch1mneyyy/dsh-Go/actions/runs/46997748462 — dark (conclusion: `cancelled`), 2026-12-02 23:47 UTC
- Dark since: 2026-11-30 06:44 UTC (first run of the current streak)
- Job / step: `engine` → `Exercise Swift phone and companion voice contracts`
- Likely cause: Canceling since a higher priority waiting request for ios-compile-refs/heads/main exists

<details><summary>End of the job log</summary>

```
Test Case '-[RunnerTests.IOSPhoneClipboardTests testExternalChangeDuringSnapshotReadRejectsWithoutWriting]' passed (0.010 seconds).
Test Case '-[RunnerTests.IOSPhoneClipboardTests testExtraRepresentationWithSameMarkerAndTextRefusesPasteAndRestore]' started.
Test Case '-[RunnerTests.IOSPhoneClipboardTests testExtraRepresentationWithSameMarkerAndTextRefusesPasteAndRestore]' passed (0.001 seconds).
Test Case '-[RunnerTests.IOSPhoneClipboardTests testFailedTargetFocusPreflightCannotReadOrChangeClipboardOrAskForStaging]' started.
Test Case '-[RunnerTests.IOSPhoneClipboardTests testFailedTargetFocusPreflightCannotReadOrChangeClipboardOrAskForStaging]' passed (0.002 seconds).
Test Case '-[RunnerTests.IOSPhoneClipboardTests testForegroundLossAfterTemporaryWriteNeverReadsBackgroundCounterOrMarker]' started.
Test Case '-[RunnerTests.IOSPhoneClipboardTests testForegroundLossAfterTemporaryWriteNeverReadsBackgroundCounterOrMarker]' passed (0.004 seconds).
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining dsh-Go!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
