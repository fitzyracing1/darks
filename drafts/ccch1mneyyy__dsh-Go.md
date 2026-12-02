<!-- dark-draft: ccch1mneyyy/dsh-Go -->
<!-- draft-state: ready -->
# Upstream issue draft: ccch1mneyyy/dsh-Go

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/ccch1mneyyy/dsh-Go/issues/new
- **Stars:** 36895 · **Generated:** 2026-12-02T18:51:00.767Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("iOS compile", "OHOS compile")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### iOS compile (`.github/workflows/ios-compile.yml`)

- Latest run on `main`: https://github.com/ccch1mneyyy/dsh-Go/actions/runs/46934845082 — dark (conclusion: `cancelled`), 2026-12-02 17:51 UTC
- Dark since: 2026-11-30 06:44 UTC (first run of the current streak)
- Job / step: `compile` → `Compile for a device, unsigned`
- Likely cause: Canceling since a higher priority waiting request for ios-compile-refs/heads/main exists

<details><summary>End of the job log</summary>

```
  windows_file_picker 2.0.1 (2.0.2 available)
  xml 7.0.1 (7.1.0 available)
Got dependencies!
52 packages have newer versions incompatible with dependency constraints.
Try `flutter pub outdated` for more information.
Warning: Building for device with codesigning disabled. You will have to manually codesign before deploying to device.
Building io.github.ccch1mneyyy.dshgo for device (ios-release)...
##[error]The operation was canceled.
```

</details>

### OHOS compile (`.github/workflows/ohos-compile.yml`)

- Latest run on `main`: https://github.com/ccch1mneyyy/dsh-Go/actions/runs/46935836028 — dark (conclusion: `cancelled`), 2026-12-02 18:08 UTC
- Dark since: 2026-12-02 18:08 UTC (first run of the current streak)
- Job / step: `compile` → `Run actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1`
- Likely cause: Canceling since a higher priority waiting request for ohos-compile-refs/heads/main exists

<details><summary>End of the job log</summary>

```
[command]/opt/homebrew/bin/git submodule foreach --recursive git config --local --show-origin --name-only --get-regexp remote.origin.url
[command]/opt/homebrew/bin/git config --file /Users/runner/work/_temp/git-credentials-caa23c14-eeb0-46dc-ad0e-c30a8a01490c.config http.https://github.com/.extraheader AUTHORIZATION: basic ***
[command]/opt/homebrew/bin/git config --local includeIf.gitdir:/Users/runner/work/dsh-Go/dsh-Go/.git.path /Users/runner/work/_temp/git-credentials-caa23c14-eeb0-46dc-ad0e-c30a8a01490c.config
[command]/opt/homebrew/bin/git config --local includeIf.gitdir:/Users/runner/work/dsh-Go/dsh-Go/.git/worktrees/*.path /Users/runner/work/_temp/git-credentials-caa23c14-eeb0-46dc-ad0e-c30a8a01490c.config
[command]/opt/homebrew/bin/git config --local includeIf.gitdir:/github/workspace/.git.path /github/runner_temp/git-credentials-caa23c14-eeb0-46dc-ad0e-c30a8a01490c.config
[command]/opt/homebrew/bin/git config --local includeIf.gitdir:/github/workspace/.git/worktrees/*.path /github/runner_temp/git-credentials-caa23c14-eeb0-46dc-ad0e-c30a8a01490c.config
[command]/opt/homebrew/bin/git -c protocol.version=2 fetch --no-tags --prune --no-recurse-submodules --depth=1 origin +78d0467f65362ebe1b26e7c48d8cc222540b6740:refs/remotes/origin/main
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining dsh-Go!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
