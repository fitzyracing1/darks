<!-- dark-draft: anomalyco/opencode -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/opencode

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/opencode/issues/new
- **Stars:** 233048 · **Generated:** 2026-12-14T18:42:08.876Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 5 workflows dark on dev ("release", "check-cli-rs", "check-test", +2 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### release (`.github/workflows/release.yml`)

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/49287120136 — dark (conclusion: `failure`), 2026-12-14 12:33 UTC
- Dark since: 2026-12-14 00:51 UTC (first run of the current streak)
- Job / step: `pack-desktop / verify-signed (windows-x64, windows, x64, blacksmith-4vcpu-windows-2025, sign-desktop-windows-app)` → `Run ./.github/release/download`
- Likely cause: The strategy configuration was canceled because "pack-desktop.verify-signed.macos-x64_macos_x64_macos" failed

<details><summary>End of the job log</summary>

```
Found 33 artifact(s)
Filtering artifacts by pattern 'sign-desktop-windows-app'
Preparing to download the following artifacts:
- sign-desktop-windows-app (ID: 16755219589, Size: 796280644, Expected Digest: sha256:9d5626c650ab50aeaaceca93563d13d9b8e781c8496dd5c2c558822909c9252a)
Redirecting to blob download url: https://productionresultssa13.blob.core.windows.net/actions-results/aae64b9b-afa9-8eb2-be4e-b360a51d9d75/workflow-job-run-33b444fd-ef3f-544e-86fa-1502fa8e894c/artifacts/bfe962078859df90…
Starting download of artifact to: C:\runner\_work\_temp\in\sign-desktop-windows-app
(node:10024) [DEP0005] DeprecationWarning: Buffer() is deprecated due to security and usability issues. Please use the Buffer.alloc(), Buffer.allocUnsafe(), or Buffer.from() methods instead.
##[error]The operation was canceled.
```

</details>

### check-cli-rs (`.github/workflows/check-cli-rs.yml`)

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/49322832258 — dark (conclusion: `cancelled`), 2026-12-14 15:31 UTC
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

### check-test (`.github/workflows/check-test.yml`)

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/49359308535 — dark (conclusion: `failure`), 2026-12-14 18:22 UTC
- Dark since: 2026-12-14 13:49 UTC (first run of the current streak)
- Job / step: `build web` → `Build Rune Web`
- Likely cause: 573 |        throw ("Web bundle size budget exceeded: " + ($budgetFailures - …

<details><summary>End of the job log</summary>

```
Exception: /home/runner/_work/opencode/opencode/packages/desktop/scripts/web.ps1:573
Line |
 573 |        throw ("Web bundle size budget exceeded: " + ($budgetFailures - …
     |        ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
     | Web bundle size budget exceeded: app_bg.wasm raw size 32.19 MiB
     | (33,749,883 B) exceeded WASM_BUDGET_RAW_MB=32.00 MiB; app_bg.wasm.br
     | size 9.60 MiB (10,061,753 B) exceeded WASM_BUDGET_BR_MB=9.50 MiB
##[error]Process completed with exit code 1.
```

</details>

### deploy-site (`.github/workflows/deploy-site.yml`)

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/49361194803 — dark (conclusion: `cancelled`), 2026-12-14 18:31 UTC
- Dark since: 2026-12-14 18:30 UTC (first run of the current streak)
- Likely cause: run cancelled

### deploy (`.github/workflows/deploy.yml`)

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/49361194939 — dark (conclusion: `cancelled`), 2026-12-14 18:31 UTC
- Dark since: 2026-12-14 18:30 UTC (first run of the current streak)
- Likely cause: run cancelled

If this is already known or expected, feel free to close. Thanks for maintaining opencode!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
