<!-- dark-draft: ccch1mneyyy/dsh-Go -->
<!-- draft-state: ready -->
# Upstream issue draft: ccch1mneyyy/dsh-Go

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/ccch1mneyyy/dsh-Go/issues/new
- **Stars:** 65522 · **Generated:** 2026-12-20T00:49:26.794Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("iOS compile", "CI")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### iOS compile (`.github/workflows/ios-compile.yml`)

- Latest run on `main`: https://github.com/ccch1mneyyy/dsh-Go/actions/runs/50540202294 — dark (conclusion: `failure`), 2026-12-19 21:11 UTC
- Dark since: 2026-12-17 03:32 UTC (first run of the current streak)
- Job / step: `engine` → `Capture the native pet renderer in the simulator`
- Likely cause: |     '- error: cannot find 'AppLocalizer' in scope

<details><summary>End of the job log</summary>

```
/Users/runner/work/dsh-Go/dsh-Go/app/ios/Runner/PetOverlay/PetOverlayFrameRenderer.swift:168:5: error: cannot find 'AppLocalizer' in scope
166 |
167 |   private static var pausedLine: String {
168 |     AppLocalizer.string("Paused · Return to DSH Go to continue or stop")
    |     `- error: cannot find 'AppLocalizer' in scope
169 |   }
170 | }
##[error]Process completed with exit code 1.
```

</details>

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/ccch1mneyyy/dsh-Go/actions/runs/50540202319 — dark (conclusion: `failure`), 2026-12-19 21:11 UTC
- Dark since: 2026-12-19 21:11 UTC (first run of the current streak)
- Job / step: `Dart packages` → `Analyze and test the packages side by side`
- Likely cause: packages/dsh_remote failed; its log is in the group above

<details><summary>End of the job log</summary>

```
Skip: set DSH_REMOTE_LIVE_SERVER, DSH_REMOTE_LIVE_EMAIL, DSH_REMOTE_PASSWORD
⏭️ test/live_remote_test.dart: the app-facing DshClient API works remotely (no prompts) (skipped)
Skip: set DSH_REMOTE_LIVE_SERVER, DSH_REMOTE_LIVE_EMAIL, DSH_REMOTE_PASSWORD
⏭️ test/live_remote_test.dart: file upload is unary and does not enable stream uplinks (skipped)
Skip: set DSH_REMOTE_LIVE_SERVER, DSH_REMOTE_LIVE_EMAIL, DSH_REMOTE_PASSWORD
⏭️ test/live_remote_test.dart: reconnect resyncs watch(); a rotated token keeps working (skipped)
Skip: set DSH_REMOTE_LIVE_SERVER, DSH_REMOTE_LIVE_EMAIL, DSH_REMOTE_PASSWORD
##[error]830 tests passed, 1 failed, 4 skipped.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining dsh-Go!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
