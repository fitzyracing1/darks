<!-- dark-draft: microsoft/FreeHand -->
<!-- draft-state: ready -->
# Upstream issue draft: microsoft/FreeHand

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/microsoft/FreeHand/issues/new
- **Stars:** 14486 · **Generated:** 2026-12-24T12:38:57.998Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow failing on main since 2026-12-24
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-12-24. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/microsoft/FreeHand/actions/runs/51535315136 — dark (conclusion: `failure`), 2026-12-24 07:23 UTC
- Dark since: 2026-12-24 07:22 UTC (first run of the current streak)
- Job / step: `Browser (macos-latest, shard 3/3)` → `Browser interactions and journeys`
- Likely cause: 1 failed, 152 passed, 3003 deselected in 557.35s (0:09:17)

<details><summary>End of the job log</summary>

```
3.50s call     tests/test_web_branch_picker.py::test_all_branches_can_be_searched_and_main_selected[new-worktree]
3.33s call     tests/test_web_toasts.py::test_default_notice_has_three_seconds_to_read_and_follows_theme
3.23s setup    tests/test_web_feel.py::test_making_a_connection_the_default_moves_its_badge_and_says_so
3.09s setup    tests/test_web_feel.py::test_archiving_and_deleting_can_be_undone_from_the_toast
=========================== short test summary info ============================
FAILED tests/test_web_feel.py::test_a_menu_grows_from_its_control_and_a_dialog_comes_forward - AssertionError: timed out waiting for: document.querySelector('.toast.out') !== null (notice, focus: ['', 'input']; JS error…
1 failed, 152 passed, 3003 deselected in 557.35s (0:09:17)
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining FreeHand!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
