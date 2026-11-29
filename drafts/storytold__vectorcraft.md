<!-- dark-draft: storytold/vectorcraft -->
<!-- draft-state: ready -->
# Upstream issue draft: storytold/vectorcraft

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/storytold/vectorcraft/issues/new
- **Stars:** 12197 · **Generated:** 2026-11-29T18:37:46.113Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 5 workflows dark on main ("SonarCloud", "Release", "FreeBSD", +2 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### SonarCloud (`.github/workflows/sonarcloud.yml`)

- Latest run on `main`: https://github.com/storytold/vectorcraft/actions/runs/46294915824 — dark (conclusion: `cancelled`), 2026-11-29 18:23 UTC
- Dark since: 2026-11-27 22:28 UTC (first run of the current streak)
- Likely cause: run cancelled

### Release (`.github/workflows/release.yml`)

- Latest run on `main`: https://github.com/storytold/vectorcraft/actions/runs/46217841670 — dark (conclusion: `failure`), 2026-11-29 02:53 UTC
- Dark since: 2026-11-29 02:53 UTC (first run of the current streak)
- Job / step: `credits / refresh` → `Refresh contributor credits for this release commit`
- Likely cause: Not Found

<details><summary>End of the job log</summary>

```
/home/runner/work/_temp/git-credentials-3dff6665-1a44-4e1a-845d-feee46af12a9.config
/github/runner_temp/git-credentials-3dff6665-1a44-4e1a-845d-feee46af12a9.config
/github/runner_temp/git-credentials-3dff6665-1a44-4e1a-845d-feee46af12a9.config
Removing credentials config '/home/runner/work/_temp/git-credentials-3dff6665-1a44-4e1a-845d-feee46af12a9.config'
##[start-action display=Generate and validate contributor credits;id=__self.__run]
Contributor refresh failed: gh failed: gh: Not Found
Not Found
##[error]Process completed with exit code 1.
```

</details>

### FreeBSD (`.github/workflows/freebsd.yml`)

- Latest run on `main`: https://github.com/storytold/vectorcraft/actions/runs/46224577034 — dark (conclusion: `failure`), 2026-11-29 04:23 UTC
- Dark since: 2026-11-29 04:23 UTC (first run of the current streak)
- Job / step: `freebsd / FreeBSD 15 aarch64 (build + test)` → `Build and test`
- Likely cause: The job has exceeded the maximum execution time of 5h0m0s

<details><summary>End of the job log</summary>

```
   Compiling winresource v0.1.34
   Compiling socket2 v0.6.5
   Compiling vectorcraft v0.24.1 (/home/runner/work/vectorcraft/vectorcraft/apps/vectorcraft)
   Compiling craft-psd v0.1.0 (https://github.com/storytold/craft-libs?rev=610c86792a02aa3d416926ee44e3ec3788dea853#610c8679)
   Compiling weezl v0.2.1
   Compiling vectorcraft-cli v0.24.1 (/home/runner/work/vectorcraft/vectorcraft/apps/vectorcraft-cli)
   Compiling vectorcraft-web v0.24.1 (/home/runner/work/vectorcraft/vectorcraft/apps/vectorcraft-web)
##[error]The operation was canceled.
```

</details>

### Windows ARM64 (`.github/workflows/windows-arm64.yml`)

- Latest run on `main`: https://github.com/storytold/vectorcraft/actions/runs/46227965348 — dark (conclusion: `cancelled`), 2026-11-29 05:10 UTC
- Dark since: 2026-11-29 05:10 UTC (first run of the current streak)
- Job / step: `windows-arm64 / package (cross-compiled on x64)` → `Build and package (unsigned)`
- Likely cause: The job has exceeded the maximum execution time of 1h30m0s

<details><summary>End of the job log</summary>

```
   Compiling enum-map-derive v1.0.1
   Compiling enum-map v3.1.0
   Compiling vectorcraft v0.24.1 (D:\a\vectorcraft\vectorcraft\apps\vectorcraft)
   Compiling resvg v0.45.1
   Compiling egui_extras v0.37.0 (https://github.com/storytold/egui.git?rev=932a73b28560acb1a695533307b2cd0d66a42081#932a73b2)
   Compiling vectorcraft-mcp v0.24.1 (D:\a\vectorcraft\vectorcraft\crates\mcp)
   Compiling vectorcraft-cli v0.24.1 (D:\a\vectorcraft\vectorcraft\apps\vectorcraft-cli)
##[error]The operation was canceled.
```

</details>

### Affinity 3 corpus (`.github/workflows/affinity-corpus.yml`)

- Latest run on `main`: https://github.com/storytold/vectorcraft/actions/runs/46294915473 — dark (conclusion: `cancelled`), 2026-11-29 18:23 UTC
- Dark since: 2026-11-29 18:23 UTC (first run of the current streak)
- Job / step: `affinity3 / gate (ubuntu-24.04)` → `Run actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1`
- Likely cause: Canceling since a higher priority waiting request for affinity-corpus-refs/heads/main exists

<details><summary>End of the job log</summary>

```
hint: Names commonly chosen instead of 'master' are 'main', 'trunk' and
hint: 'development'. The just-created branch can be renamed via this command:
hint:
hint: 	git branch -m <name>
hint:
hint: Disable this message with "git config set advice.defaultBranchName false"
Initialized empty Git repository in /home/runner/work/vectorcraft/vectorcraft/.git/
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining vectorcraft!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
