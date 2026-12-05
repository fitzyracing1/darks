<!-- dark-draft: storytold/photocraft -->
<!-- draft-state: ready -->
# Upstream issue draft: storytold/photocraft

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/storytold/photocraft/issues/new
- **Stars:** 82988 · **Generated:** 2026-12-05T00:54:11.061Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("CI", "Documentation")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/47447037564 — dark (conclusion: `cancelled`), 2026-12-04 23:28 UTC
- Dark since: 2026-12-04 08:22 UTC (first run of the current streak)
- Job / step: `git-sources / Git dependencies come from storytold` → `Run storytold/craft-common-actions/actions/check-git-sources@main`
- Likely cause: The job has exceeded the maximum execution time of 5m0s

<details><summary>End of the job log</summary>

```
includeif.gitdir:/github/workspace/.git/worktrees/*.path
/home/runner/work/_temp/git-credentials-f49cff3d-4270-44f6-9156-01737bf5a654.config
/home/runner/work/_temp/git-credentials-f49cff3d-4270-44f6-9156-01737bf5a654.config
/github/runner_temp/git-credentials-f49cff3d-4270-44f6-9156-01737bf5a654.config
/github/runner_temp/git-credentials-f49cff3d-4270-44f6-9156-01737bf5a654.config
Removing credentials config '/home/runner/work/_temp/git-credentials-f49cff3d-4270-44f6-9156-01737bf5a654.config'
##[start-action display=Git dependencies come from storytold;id=__storytold_craft-common-actions.__run]
##[error]The operation was canceled.
```

</details>

### Documentation (`.github/workflows/docs.yml`)

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/47446508139 — dark (conclusion: `cancelled`), 2026-12-04 23:24 UTC
- Dark since: 2026-12-04 11:26 UTC (first run of the current streak)
- Job / step: `mdBook build / gate (artcraft-k8s-main)` → `Post Setup`
- Likely cause: The job has exceeded the maximum execution time of 15m0s

<details><summary>End of the job log</summary>

```
  - /home/runner/_work/photocraft/photocraft/crates/tablet/Cargo.toml
  - /home/runner/_work/photocraft/photocraft/crates/testkit/Cargo.toml
  - /home/runner/_work/photocraft/photocraft/crates/text/Cargo.toml
  - /home/runner/_work/photocraft/photocraft/crates/ui-egui/Cargo.toml
  - /home/runner/_work/photocraft/photocraft/crates/vector/Cargo.toml
  - /home/runner/_work/photocraft/photocraft/rust-toolchain.toml
  - /home/runner/_work/photocraft/photocraft/xtask/Cargo.toml
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining photocraft!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
