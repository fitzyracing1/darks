<!-- dark-draft: l0ng-ai/openidea -->
<!-- draft-state: ready -->
# Upstream issue draft: l0ng-ai/openidea

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/l0ng-ai/openidea/issues/new
- **Stars:** 11862 · **Generated:** 2026-12-03T01:11:12.118Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow failing on main since 2026-12-01
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-12-01. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/l0ng-ai/openidea/actions/runs/46982222859 — dark (conclusion: `failure`), 2026-12-02 22:10 UTC
- Dark since: 2026-12-01 23:27 UTC (first run of the current streak)
- Job / step: `Rust (macos-latest)` → `Run cargo nextest run --workspace --no-fail-fast`
- Likely cause: The job has exceeded the maximum execution time of 1h0m0s

<details><summary>End of the job log</summary>

```
        PASS [   5.795s] (6153/7641) ide-svn::settings an_unknown_prompt_fails_the_command
        PASS [   3.830s] (6154/7641) ide-svn::shelf a_moved_file_is_shelved_with_its_source
        PASS [   4.167s] (6155/7641) ide-svn::working_copy a_base_size_without_pristine_copies
        PASS [   5.072s] (6156/7641) ide-svn::working_copy a_commit_never_takes_unselected_changes
        PASS [   8.209s] (6157/7641) ide-svn::working_copy a_case_only_rename_keeps_the_file_and_its_history
        PASS [   2.097s] (6158/7641) ide-svn::working_copy a_folder_diffs_its_properties
        PASS [   5.893s] (6159/7641) ide-svn::working_copy a_folder_inside_a_checkout_is_a_working_copy_of_that_folder
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining openidea!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
