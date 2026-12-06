<!-- dark-draft: ccch1mneyyy/dsh-Go -->
<!-- draft-state: ready -->
# Upstream issue draft: ccch1mneyyy/dsh-Go

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/ccch1mneyyy/dsh-Go/issues/new
- **Stars:** 39102 · **Generated:** 2026-12-06T06:43:27.750Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: "iOS compile" workflow getting cancelled on main since 2026-12-06
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **iOS compile** workflow (`.github/workflows/ios-compile.yml`) on `main` has been getting cancelled since 2026-12-06. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/ccch1mneyyy/dsh-Go/actions/runs/47611547477 — dark (conclusion: `cancelled`), 2026-12-06 05:07 UTC
- Dark since: 2026-12-06 01:54 UTC (first run of the current streak)
- Job / step: `engine` → `Exercise Swift phone and companion voice contracts`
- Likely cause: Canceling since a higher priority waiting request for ios-compile-refs/heads/main exists

<details><summary>End of the job log</summary>

```
Test session results, code coverage, and logs:
	/Users/runner/work/_temp/swift-contracts.xcresult
Failing tests:
	IOSAudioSessionCoordinatorTests.testBackgroundLeaseDestructionStillStopsItsOutputBeforePreemption()
** TEST FAILED **
Testing started
##[notice]IOSPhoneSelfRunnerTests 16, IOSPhonePairingStoreTests 13, IOSPhoneCoreDeviceTests 37, IOSPhoneScreenTests 38, IOSPhoneDDIBackgroundTests 4, IOSPhoneOperationTests 36, IOSPhoneApprovalTests 8, IOSPhoneClipboard…
##[error]IOSAudioSessionCoordinatorTests.testBackgroundLeaseDestructionStillStopsItsOutputBeforePreemption() Failed IOSAudioSessionCoordinatorTests.swift:837: Asynchronous wait failed: Exceeded timeout of 2 seconds, wit…
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining dsh-Go!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
