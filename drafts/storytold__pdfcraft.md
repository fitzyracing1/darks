<!-- dark-draft: storytold/pdfcraft -->
<!-- draft-state: ready -->
# Upstream issue draft: storytold/pdfcraft

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/storytold/pdfcraft/issues/new
- **Stars:** 22355 · **Generated:** 2026-12-02T12:54:34.382Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("FreeBSD", "CI")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### FreeBSD (`.github/workflows/freebsd.yml`)

- Latest run on `main`: https://github.com/storytold/pdfcraft/actions/runs/46804164653 — dark (conclusion: `failure`), 2026-12-02 03:39 UTC
- Dark since: 2026-11-29 03:31 UTC (first run of the current streak)
- Job / step: `freebsd / FreeBSD 15 x86_64 (build + test)` → `Build and test`
- Likely cause: The action has timed out.

<details><summary>End of the job log</summary>

```
   Doc-tests pdfcraft_xfdf
running 0 tests
test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s
error: 3 targets failed:
    `-p pdfcraft --bin pdfcraft`
    `-p pdfcraft-ui-egui --test it`
    `-p pdfcraft-ui-egui --test page_shadows`
##[error]Process completed with exit code 101.
```

</details>

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/storytold/pdfcraft/actions/runs/46868528777 — dark (conclusion: `cancelled`), 2026-12-02 11:10 UTC
- Dark since: 2026-11-30 12:45 UTC (first run of the current streak)
- Job / step: `gate / gate (windows-latest)` → `Gate`
- Likely cause: The job has exceeded the maximum execution time of 1h30m0s

<details><summary>End of the job log</summary>

```
test paste_ownership::leaving_image_controller_cannot_leave_hidden_image_owning_delete ... ok
test paste_ownership::legacy_text_delete_survives_switching_out_of_the_image_tool ... ok
test pageboxes::set_page_boxes_dialog_applies_margins_to_the_chosen_pages ... ok
test paste_ownership::whole_page_actions_do_not_require_a_selection ... ok
test paste_ownership::original_image_selection_owns_delete_over_hidden_added_image ... ok
test paste_ownership::shared_xobject_original_occurrence_owns_delete ... ok
test paste_ownership::whole_page_actions_still_require_copy_permission ... ok
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining pdfcraft!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
