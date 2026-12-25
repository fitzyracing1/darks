<!-- dark-draft: Lee-xeo/Claude-Cage -->
<!-- draft-state: ready -->
# Upstream issue draft: Lee-xeo/Claude-Cage

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/Lee-xeo/Claude-Cage/issues/new
- **Stars:** 12593 · **Generated:** 2026-12-25T06:43:14.180Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Three-platform checks and test packages" workflow failing on main since 2026-12-25
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Three-platform checks and test packages** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-12-25. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/Lee-xeo/Claude-Cage/actions/runs/51732582660 — dark (conclusion: `failure`), 2026-12-25 05:32 UTC
- Dark since: 2026-12-25 05:32 UTC (first run of the current streak)
- Job / step: `macos-intel / checks` → `Go tests and vet`
- Likely cause: FAIL

<details><summary>End of the job log</summary>

```
FAIL
FAIL	github.com/Lee-xeo/Claude-Cage/internal/workbench	388.713s
ok  	github.com/Lee-xeo/Claude-Cage/shared/guestidentity	1.216s
?   	github.com/Lee-xeo/Claude-Cage/shared/processid	[no test files]
?   	github.com/Lee-xeo/Claude-Cage/shared/socketpath	[no test files]
FAIL
make: *** [test-go] Error 1
##[error]Process completed with exit code 2.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining Claude-Cage!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
