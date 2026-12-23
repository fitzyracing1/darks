<!-- dark-draft: microsoft/FreeHand -->
<!-- draft-state: ready -->
# Upstream issue draft: microsoft/FreeHand

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/microsoft/FreeHand/issues/new
- **Stars:** 14311 · **Generated:** 2026-12-23T12:39:44.453Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow failing on main since 2026-12-21
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-12-21. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/microsoft/FreeHand/actions/runs/51303612824 — dark (conclusion: `failure`), 2026-12-23 09:57 UTC
- Dark since: 2026-12-21 19:09 UTC (first run of the current streak)
- Job / step: `Browser (macos-latest, shard 2/3)` → `Browser interactions and journeys`
- Likely cause: 180 passed, 2865 deselected, 1 error in 500.72s (0:08:20)

<details><summary>End of the job log</summary>

```
2.89s call     tests/test_web_model_picker_groups.py::test_short_windows_keep_the_panel_off_the_chip
2.63s setup    tests/test_web_feel.py::test_one_turn_has_no_rail_of_marks_beside_it
2.46s call     tests/test_web_interactions.py::test_seeded_pointer_sequences_keep_one_popup_and_preserve_the_draft
2.44s call     tests/test_web_suggestions.py::test_accepted_suggestion_does_not_return_after_a_turn_or_session_change_or_attachment
=========================== short test summary info ============================
ERROR tests/test_web_progress.py::test_on_by_default_and_switches_without_a_cost_question - TimeoutError: timed out
180 passed, 2865 deselected, 1 error in 500.72s (0:08:20)
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining FreeHand!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
