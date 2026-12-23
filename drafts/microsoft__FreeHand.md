<!-- dark-draft: microsoft/FreeHand -->
<!-- draft-state: ready -->
# Upstream issue draft: microsoft/FreeHand

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/microsoft/FreeHand/issues/new
- **Stars:** 14362 · **Generated:** 2026-12-23T18:36:51.411Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow failing on main since 2026-12-21
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-12-21. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/microsoft/FreeHand/actions/runs/51392504240 — dark (conclusion: `failure`), 2026-12-23 17:18 UTC
- Dark since: 2026-12-21 19:09 UTC (first run of the current streak)
- Job / step: `Core (windows-latest, Python 3.14)` → `Run uv run --no-sync python .github/scripts/ci.py parallel --shards 3 -- uv run --no-sync pytest -q --suite=core --durations=20 --junitxml=test-results/core-shard-{shard}.xml -o faulthandler_timeout=120`
- Likely cause: 1 failed, 814 passed, 24 skipped, 2173 deselected, 1 warning in 459.08s (0:07:39)

<details><summary>End of the job log</summary>

```
4.20s call     tests/test_tui_fixes.py::test_new_starts_on_a_clean_page_and_keeps_this_processes_model_and_effort
4.12s call     tests/test_interactive.py::test_repl_sends_a_message_with_context_runs_a_command_and_quits
3.52s call     tests/test_tui_audit.py::test_a_leading_space_sends_literal_text_and_absolute_paths_remain_messages[ /quit]
=========================== short test summary info ===========================
FAILED tests/test_user_input.py::test_answer_during_work_reaches_the_next_step_once - assert (not True)
 +  where True = <freehand.control.Controller object at 0x0000018DD004F620>.busy
1 failed, 814 passed, 24 skipped, 2173 deselected, 1 warning in 459.08s (0:07:39)
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining FreeHand!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
