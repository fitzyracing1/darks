<!-- dark-draft: Lee-xeo/Claude-Cage -->
<!-- draft-state: ready -->
# Upstream issue draft: Lee-xeo/Claude-Cage

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/Lee-xeo/Claude-Cage/issues/new
- **Stars:** 10012 · **Generated:** 2026-12-02T12:54:34.382Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Three-platform checks and test packages" workflow failing on main since 2026-12-01
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Three-platform checks and test packages** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-12-01. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/Lee-xeo/Claude-Cage/actions/runs/46875380914 — dark (conclusion: `failure`), 2026-12-02 11:51 UTC
- Dark since: 2026-12-01 18:21 UTC (first run of the current streak)
- Job / step: `windows / development (windows-2022)` → `Build, test and install the unsigned development package`
- Likely cause: Program "go.exe" ended with non-zero exit code: 1 (0x00000001).

<details><summary>End of the job log</summary>

```
ok  	github.com/Lee-xeo/Claude-Cage/internal/vm	15.709s
?   	github.com/Lee-xeo/Claude-Cage/internal/vm/vmtest	[no test files]
ok  	github.com/Lee-xeo/Claude-Cage/internal/vmname	0.016s
ok  	github.com/Lee-xeo/Claude-Cage/internal/workbench	81.005s
ok  	github.com/Lee-xeo/Claude-Cage/packaging/windows	0.013s
FAIL
Phase failed after 161s: Go and desktop shell tests
##[error]Program "go.exe" ended with non-zero exit code: 1 (0x00000001).
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining Claude-Cage!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
