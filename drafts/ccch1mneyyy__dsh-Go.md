<!-- dark-draft: ccch1mneyyy/dsh-Go -->
<!-- draft-state: ready -->
# Upstream issue draft: ccch1mneyyy/dsh-Go

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/ccch1mneyyy/dsh-Go/issues/new
- **Stars:** 35594 · **Generated:** 2026-12-01T07:00:37.107Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("iOS compile", "CI")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### iOS compile (`.github/workflows/ios-compile.yml`)

- Latest run on `main`: https://github.com/ccch1mneyyy/dsh-Go/actions/runs/46576110666 — dark (conclusion: `failure`), 2026-12-01 04:29 UTC
- Dark since: 2026-11-30 06:44 UTC (first run of the current streak)
- Job / step: `engine` → `Drive other apps with the phone runner`
- Likely cause: IOSAudioSessionCoordinatorTests.testBackgroundLeaseDestructionStillStopsItsOutputBeforePreemption() Failed IOSAudioSessionCoordinatorTests.swift:837: Asynchronous wait failed: Exceeded timeout of 2 seconds, with unfulfilled expectations: "q

<details><summary>End of the job log</summary>

```
[12] 列表项 "Kate Bell"
##[notice][phone-runner] frame changed (read 1 of 3): 95963/3162132 pixels, largest 120, box 102,358-1196,2618, size 1206x2622
[phone-runner] front app changing (read 1 of 3)
[phone-runner] focused field reports no value (placeholder 6 characters)
[phone-runner] frame changed: 410502/3162132 pixels, largest 255, box 54,224-1198,2507, size 1206x2622
[phone-runner] focused field reports no value (placeholder 6 characters)
[phone-runner] focused field reports no value (placeholder 6 characters)
##[error]typing didn't reach the field: 文字已经输入，但输入框读回的内容和要输入的不完全一样；请重新 screen 核对，不要重复输入。
```

</details>

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/ccch1mneyyy/dsh-Go/actions/runs/46576110771 — dark (conclusion: `failure`), 2026-12-01 04:29 UTC
- Dark since: 2026-12-01 01:25 UTC (first run of the current streak)
- Job / step: `Flutter 0` → `Test every third file`
- Likely cause: Building native assets failed. See the logs for more details.

<details><summary>End of the job log</summary>

```
Original cause: Unexpected response code: 618 jwt:expired
#0      PrecompiledFromGithubAssets._fetchFromSource (package:sqlite3/src/hook/compile/description.dart:334:9)
<asynchronous suspension>
#1      PrecompiledBinary.fetch.<anonymous closure>.<anonymous closure> (package:sqlite3/src/hook/compile/description.dart:215:9)
<asynchronous suspension>
  stdout:
Building native assets failed. See the logs for more details.
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining dsh-Go!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
