<!-- dark-draft: microsoft/FreeHand -->
<!-- draft-state: ready -->
# Upstream issue draft: microsoft/FreeHand

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/microsoft/FreeHand/issues/new
- **Stars:** 14183 · **Generated:** 2026-12-22T18:36:40.640Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow failing on main since 2026-12-21
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-12-21. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/microsoft/FreeHand/actions/runs/50904199468 — dark (conclusion: `failure`), 2026-12-21 21:32 UTC
- Dark since: 2026-12-21 19:09 UTC (first run of the current streak)
- Job / step: `Browser (macos-latest, shard 3/3)` → `Browser interactions and journeys`
- Likely cause: 146 passed, 2898 deselected, 1 error in 465.92s (0:07:45)

<details><summary>End of the job log</summary>

```
2.41s call     tests/test_web_model_picker.py::test_safe_discovery_errors_keep_manual_model_entry[404-a model ID can still be entered manually-new]
2.34s setup    tests/test_web_interactions.py::test_resize_dismisses_popups_anchored_to_the_old_layout[.workspace-menu]
2.30s call     tests/test_web_model_picker_groups.py::test_an_overview_reload_during_the_pick_keeps_the_picked_model
2.25s call     tests/test_large_attachments.py::test_browser_large_image[False]
=========================== short test summary info ============================
ERROR tests/test_web_composer.py::test_restored_queue_can_take_back_exact_duplicate_with_files_and_images - TimeoutError: timed out
146 passed, 2898 deselected, 1 error in 465.92s (0:07:45)
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining FreeHand!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
