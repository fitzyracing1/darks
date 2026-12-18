<!-- dark-draft: ccch1mneyyy/dsh-Go -->
<!-- draft-state: ready -->
# Upstream issue draft: ccch1mneyyy/dsh-Go

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/ccch1mneyyy/dsh-Go/issues/new
- **Stars:** 61555 · **Generated:** 2026-12-18T00:47:50.478Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("iOS compile", "CI")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### iOS compile (`.github/workflows/ios-compile.yml`)

- Latest run on `main`: https://github.com/ccch1mneyyy/dsh-Go/actions/runs/50104605353 — dark (conclusion: `failure`), 2026-12-17 16:43 UTC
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

- Latest run on `main`: https://github.com/ccch1mneyyy/dsh-Go/actions/runs/50129853833 — dark (conclusion: `failure`), 2026-12-17 18:45 UTC
- Dark since: 2026-12-17 15:25 UTC (first run of the current streak)
- Job / step: `Runtime, bridge and memory replay` → `Unit tests`
- Likely cause: 'test timed out after 60000ms'

<details><summary>End of the job log</summary>

```
ℹ skipped 230
ℹ todo 0
ℹ duration_ms 69559.951888
✖ failing tests:
test at runtime/tests/agent-gateway.test.mjs:321:1
✖ gateway: a large transfer is not held up by a stream nobody reads, which is held to its credit (60011.254382ms)
  'test timed out after 60000ms'
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining dsh-Go!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
