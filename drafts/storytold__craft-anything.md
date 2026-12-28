<!-- dark-draft: storytold/craft-anything -->
<!-- draft-state: ready -->
# Upstream issue draft: storytold/craft-anything

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/storytold/craft-anything/issues/new
- **Stars:** 56485 · **Generated:** 2026-12-28T06:52:34.343Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "FreeBSD" workflow failing on main since 2026-12-25
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **FreeBSD** workflow (`.github/workflows/freebsd.yml`) on `main` has been failing since 2026-12-25. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/storytold/craft-anything/actions/runs/52209546404 — dark (conclusion: `failure`), 2026-12-28 02:26 UTC
- Dark since: 2026-12-25 02:25 UTC (first run of the current streak)
- Job / step: `freebsd / FreeBSD 15 x86_64 (build + test)` → `Build and test`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
        PASS [   2.084s] (2341/6563) craft-anything-engine tools::build_tools::tests::a_projects_own_command_limit_is_its_builders_ceiling
        PASS [  16.932s] (2342/6563) craft-anything-engine pins::tests::a_websites_pin_refuses_links_that_multiply_its_files_but_copies_a_few
────────────
     Summary [  64.937s] 2342/6563 tests run: 2341 passed, 1 failed, 40 skipped
        FAIL [   0.032s] (2339/6563) craft-anything-engine tools::deep::tests::a_ghidra_without_a_decompiler_says_so_until_it_is_built
warning: 4221/6563 tests were not run due to test failure (run with --no-fail-fast to run all tests, or run with --max-fail)
error: test run failed
##[error]Process completed with exit code 100.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining craft-anything!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
