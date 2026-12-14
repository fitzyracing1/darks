<!-- dark-draft: anomalyco/opencode -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/opencode

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/opencode/issues/new
- **Stars:** 232980 · **Generated:** 2026-12-14T12:47:07.984Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on dev ("release", "nightly-beta", "check-cli-rs")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### release (`.github/workflows/release.yml`)

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/49229961445 — dark (conclusion: `cancelled`), 2026-12-14 06:48 UTC
- Dark since: 2026-12-14 00:51 UTC (first run of the current streak)
- Job / step: `publish-npm` → `Publish`
- Likely cause: The run was canceled by @Hona.

<details><summary>End of the job log</summary>

```
npm notice
npm notice npm tokens that bypass 2FA are being restricted for account changes and direct publishing. Learn how to prepare: https://gh.io/npm-gat-bypass2fa-deprecation
npm notice Publishing to https://registry.npmjs.org/ with tag dev and public access
npm notice publish Signed provenance statement with source and build information from GitHub Actions
npm notice publish Provenance statement published to transparency log: https://search.sigstore.dev/?logIndex=4392660549
npm notice Your package is being processed and may take a few minutes to become available.
+ @opencode/cli-linux-x64@0.0.0-dev-1451
##[error]The operation was canceled.
```

</details>

### nightly-beta (`.github/workflows/nightly-beta.yml`)

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/49254986577 — dark (conclusion: `failure`), 2026-12-14 09:30 UTC
- Dark since: 2026-12-14 09:30 UTC (first run of the current streak)
- Job / step: `dispatch` → `Dispatch beta test runs`
- Likely cause: could not create workflow dispatch event: HTTP 422: No ref found for: beta (https://api.github.com/repos/anomalyco/opencode/actions/workflows/396447938/dispatches)

<details><summary>End of the job log</summary>

```
Metadata: read
Secret source: Actions
Cache mode: write
Prepare workflow directory
Prepare all required actions
Complete job name: dispatch
could not create workflow dispatch event: HTTP 422: No ref found for: beta (https://api.github.com/repos/anomalyco/opencode/actions/workflows/396447938/dispatches)
##[error]Process completed with exit code 1.
```

</details>

### check-cli-rs (`.github/workflows/check-cli-rs.yml`)

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/49256199211 — dark (conclusion: `cancelled`), 2026-12-14 09:37 UTC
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
