<!-- dark-draft: anomalyco/opencode -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/opencode

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/opencode/issues/new
- **Stars:** 233099 · **Generated:** 2026-12-15T00:58:23.627Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: "check-cli-rs" workflow getting cancelled on dev since 2026-12-14
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **check-cli-rs** workflow (`.github/workflows/check-cli-rs.yml`) on `dev` has been getting cancelled since 2026-12-14. Here is what I saw, in case it's useful:

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/49380202851 — dark (conclusion: `cancelled`), 2026-12-14 20:04 UTC
- Dark since: 2026-12-14 09:31 UTC (first run of the current streak)
- Job / step: `check` → `Run bun run cargo test --locked --workspace --no-fail-fast`
- Likely cause: The job has exceeded the maximum execution time of 45m0s

<details><summary>End of the job log</summary>

```
test worktrees::a_session_moves_to_a_worktree ... ok
test worktrees::a_new_worktree_is_staged_on_home_and_created_by_the_first_submit ... ok
test worktrees::going_home_from_home_works_in_the_new_location ... ok
test worktrees::picking_a_worktree_goes_home_there ... ok
test worktrees::quick_switch_opens_pinned_sessions_and_deletes_drop_pins ... ok
test worktrees::switching_home_between_worktrees_loads_the_branch_of_each ... ok
test plugin_ownership::request_ownership_over_the_pipe ... ok
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining opencode!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
