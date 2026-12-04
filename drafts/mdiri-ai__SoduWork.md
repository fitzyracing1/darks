<!-- dark-draft: mdiri-ai/SoduWork -->
<!-- draft-state: ready -->
# Upstream issue draft: mdiri-ai/SoduWork

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/mdiri-ai/SoduWork/issues/new
- **Stars:** 9860 · **Generated:** 2026-12-04T06:48:52.586Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: "Source checks" workflow getting cancelled on main since 2026-12-03
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Source checks** workflow (`.github/workflows/ci.yml`) on `main` has been getting cancelled since 2026-12-03. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/mdiri-ai/SoduWork/actions/runs/47282120119 — dark (conclusion: `cancelled`), 2026-12-04 06:32 UTC
- Dark since: 2026-12-03 12:06 UTC (first run of the current streak)
- Job / step: `client (windows-2022)` → `Verify local attachment storage and live Hub upgrades`
- Likely cause: Canceling since a higher priority waiting request for source-Source checks-refs/heads/main exists

<details><summary>End of the job log</summary>

```
test_executed_definitions_remain_frozen_for_all_authorized_editors (tests.test_requirement_maintenance.RequirementMaintenanceTests.test_executed_definitions_remain_frozen_for_all_authorized_editors) ... ok
test_final_and_expired_dispatch_facts_release_maintenance (tests.test_requirement_maintenance.RequirementMaintenanceTests.test_final_and_expired_dispatch_facts_release_maintenance) ... Executing <Task pending name='Task…
ok
test_latest_review_on_same_delivery_controls_stage_and_destructive_operations (tests.test_requirement_maintenance.RequirementMaintenanceTests.test_latest_review_on_same_delivery_controls_stage_and_destructive_operations…
test_pending_archive_cleanup_can_resume_after_task_deletion_commits (tests.test_requirement_maintenance.RequirementMaintenanceTests.test_pending_archive_cleanup_can_resume_after_task_deletion_commits) ... Task attachmen…
ok
test_preparation_lease_and_unfinished_execution_are_not_terminal (tests.test_requirement_maintenance.RequirementMaintenanceTests.test_preparation_lease_and_unfinished_execution_are_not_terminal) ...
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining SoduWork!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
