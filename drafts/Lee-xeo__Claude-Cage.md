<!-- dark-draft: Lee-xeo/Claude-Cage -->
<!-- draft-state: ready -->
# Upstream issue draft: Lee-xeo/Claude-Cage

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/Lee-xeo/Claude-Cage/issues/new
- **Stars:** 10055 · **Generated:** 2026-12-03T01:11:12.118Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Three-platform checks and test packages" workflow failing on main since 2026-12-01
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Three-platform checks and test packages** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-12-01. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/Lee-xeo/Claude-Cage/actions/runs/46921265023 — dark (conclusion: `failure`), 2026-12-02 15:59 UTC
- Dark since: 2026-12-01 18:21 UTC (first run of the current streak)
- Job / step: `macos-intel / checks` → `Go tests and vet`
- Likely cause: FAIL

<details><summary>End of the job log</summary>

```
        ----------------------------------------------------------------------
        Ran 40 tests in 25.331s
        FAILED (failures=1)
FAIL
FAIL	github.com/Lee-xeo/Claude-Cage/internal/workbench	281.698s
FAIL
make: *** [test-go] Error 1
##[error]Process completed with exit code 2.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining Claude-Cage!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
