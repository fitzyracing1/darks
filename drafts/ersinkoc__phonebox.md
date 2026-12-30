<!-- dark-draft: ersinkoc/phonebox -->
<!-- draft-state: ready -->
# Upstream issue draft: ersinkoc/phonebox

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/ersinkoc/phonebox/issues/new
- **Stars:** 21195 · **Generated:** 2026-12-30T18:37:12.663Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "build" workflow failing on main since 2026-12-30
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **build** workflow (`.github/workflows/build.yml`) on `main` has been failing since 2026-12-30. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/ersinkoc/phonebox/actions/runs/52810226039 — dark (conclusion: `failure`), 2026-12-30 18:11 UTC
- Dark since: 2026-12-30 18:11 UTC (first run of the current streak)
- Job / step: `Agent (win-arm64)` → `Unit tests`
- Likely cause: Failed!  - Failed:     1, Passed: 11501, Skipped:     0, Total: 11502, Duration: 12 m 5 s - PhoneBox.Agent.Tests.dll (net10.0)

<details><summary>End of the job log</summary>

```
Expected: ["192.168.1.41"]
Actual:   []
  Stack Trace:
     at SonosTests.ASpeakerIsStillAskedWhileItsNameCannotBeLookedUp() in D:\a\phonebox\phonebox\agent\PhoneBox.Agent.Tests\SonosTests.cs:line 212
--- End of stack trace from previous location ---
Data collector 'Blame' message: All tests finished running, Sequence file will not be generated.
Failed!  - Failed:     1, Passed: 11501, Skipped:     0, Total: 11502, Duration: 12 m 5 s - PhoneBox.Agent.Tests.dll (net10.0)
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining phonebox!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
