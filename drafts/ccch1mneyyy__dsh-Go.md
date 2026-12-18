<!-- dark-draft: ccch1mneyyy/dsh-Go -->
<!-- draft-state: ready -->
# Upstream issue draft: ccch1mneyyy/dsh-Go

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/ccch1mneyyy/dsh-Go/issues/new
- **Stars:** 62143 · **Generated:** 2026-12-18T06:41:44.184Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("iOS compile", "CI")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### iOS compile (`.github/workflows/ios-compile.yml`)

- Latest run on `main`: https://github.com/ccch1mneyyy/dsh-Go/actions/runs/50216319877 — dark (conclusion: `failure`), 2026-12-18 03:19 UTC
- Dark since: 2026-12-17 03:32 UTC (first run of the current streak)
- Job / step: `engine` → `Exercise Swift phone and companion voice contracts`
- Likely cause: IOSAudioSessionCoordinatorTests.testBackgroundLeaseDestructionStillStopsItsOutputBeforePreemption() Failed IOSAudioSessionCoordinatorTests.swift:837: Asynchronous wait failed: Exceeded timeout of 2 seconds, with unfulfilled expectations: "q

<details><summary>End of the job log</summary>

```
Test session results, code coverage, and logs:
	/Users/runner/work/_temp/swift-contracts.xcresult
Failing tests:
	IOSAudioSessionCoordinatorTests.testBackgroundLeaseDestructionStillStopsItsOutputBeforePreemption()
** TEST FAILED **
Testing started
##[notice]IOSPhoneSelfRunnerTests 16, IOSPhonePairingStoreTests 13, IOSPhoneCoreDeviceTests 39, IOSPhoneScreenTests 38, IOSPhoneDDIBackgroundTests 5, IOSPhoneOperationTests 36, IOSPhoneApprovalTests 8, IOSPhoneClipboard…
##[error]IOSAudioSessionCoordinatorTests.testBackgroundLeaseDestructionStillStopsItsOutputBeforePreemption() Failed IOSAudioSessionCoordinatorTests.swift:837: Asynchronous wait failed: Exceeded timeout of 2 seconds, wit…
```

</details>

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/ccch1mneyyy/dsh-Go/actions/runs/50216319686 — dark (conclusion: `failure`), 2026-12-18 03:19 UTC
- Dark since: 2026-12-17 15:25 UTC (first run of the current streak)
- Job / step: `Flutter 3` → `Test this shard's files one by one`
- Likely cause: 1858 tests passed, 1 failed, 8 skipped.

<details><summary>End of the job log</summary>

```
✅ /home/runner/work/dsh-Go/dsh-Go/app/test/workspace/workspace_flows_test.dart: a new conversation with no workspace selected lists that never arrive still let the conversation start
✅ /home/runner/work/dsh-Go/dsh-Go/app/test/workspace/workspace_flows_test.dart: a new conversation with no workspace selected a remote host with its own directory keeps it
✅ /home/runner/work/dsh-Go/dsh-Go/app/test/workspace/workspace_flows_test.dart: a new conversation with no workspace selected this phone keeps its own default directory
✅ /home/runner/work/dsh-Go/dsh-Go/app/test/workspace/workspace_flows_test.dart: a new conversation with no workspace selected a remote host with no workspace at all runs it in the host default, and says so
✅ /home/runner/work/dsh-Go/dsh-Go/app/test/workspace/workspace_flows_test.dart: small screen, large text: nothing overflows drawer + switcher sheet
✅ /home/runner/work/dsh-Go/dsh-Go/app/test/workspace/workspace_flows_test.dart: small screen, large text: nothing overflows browser
✅ /home/runner/work/dsh-Go/dsh-Go/app/test/workspace/workspace_flows_test.dart: small screen, large text: nothing overflows management page + sheet
##[error]1858 tests passed, 1 failed, 8 skipped.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining dsh-Go!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
