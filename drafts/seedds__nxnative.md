<!-- dark-draft: seedds/nxnative -->
<!-- draft-state: ready -->
# Upstream issue draft: seedds/nxnative

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/seedds/nxnative/issues/new
- **Stars:** 17369 · **Generated:** 2026-12-07T00:56:25.347Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("tests", "gui-release")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### tests (`.github/workflows/tests.yml`)

- Latest run on `main`: https://github.com/seedds/nxnative/actions/runs/47723424215 — dark (conclusion: `cancelled`), 2026-12-07 00:35 UTC
- Dark since: 2026-12-06 16:43 UTC (first run of the current streak)
- Likely cause: run cancelled

### gui-release (`.github/workflows/gui-release.yml`)

- Latest run on `main`: https://github.com/seedds/nxnative/actions/runs/47723424323 — dark (conclusion: `cancelled`), 2026-12-07 00:35 UTC
- Dark since: 2026-12-07 00:18 UTC (first run of the current streak)
- Job / step: `Build and release macOS GUI (.dmg)` → `Run GUI unit tests`
- Likely cause: Canceling since a higher priority waiting request for gui-release-refs/heads/main exists

<details><summary>End of the job log</summary>

```
[command]/opt/homebrew/bin/git config --local --unset includeif.gitdir:/github/workspace/.git/worktrees/*.path \/github\/runner_temp\/git\-credentials\-88788c25\-3e2e\-4b52\-979b\-915ef9323fb3\.config
[command]/opt/homebrew/bin/git submodule foreach --recursive git config --local --show-origin --name-only --get-regexp remote.origin.url
Removing credentials config '/Users/runner/work/_temp/git-credentials-88788c25-3e2e-4b52-979b-915ef9323fb3.config'
Building for debugging...
[Constructing description]
[Planning deferred tasks]
[33 / 64] NxNativeCore
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining nxnative!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
