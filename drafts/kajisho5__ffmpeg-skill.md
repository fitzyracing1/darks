<!-- dark-draft: kajisho5/ffmpeg-skill -->
<!-- draft-state: ready -->
# Upstream issue draft: kajisho5/ffmpeg-skill

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/kajisho5/ffmpeg-skill/issues/new
- **Stars:** 12386 · **Generated:** 2026-11-29T06:44:09.141Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 4 workflows dark on main ("pages", "tests", "release", +1 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### pages (`.github/workflows/pages.yml`)

- Latest run on `main`: https://github.com/kajisho5/ffmpeg-skill/actions/runs/46233783686 — dark (conclusion: `failure`), 2026-11-29 06:30 UTC
- Dark since: 2026-11-26 11:03 UTC (first run of the current streak)
- Job / step: `build` → `Run actions/configure-pages@45bfe0192ca1faeb007ade9deae92b16b8254a0d`
- Likely cause: HttpError: API rate limit exceeded for installation. If you reach out to GitHub Support for help, please include the request ID 7400:BC98E:5027CBF:FCF80CE:6B0BC697 and timestamp 2026-11-29 06:30:47 UTC. For more on scraping GitHub and how i

<details><summary>End of the job log</summary>

```
includeif.gitdir:/github/workspace/.git/worktrees/*.path
/home/runner/work/_temp/git-credentials-b08d29a5-b2fa-4c85-9772-f5c6e708a1e6.config
/home/runner/work/_temp/git-credentials-b08d29a5-b2fa-4c85-9772-f5c6e708a1e6.config
/github/runner_temp/git-credentials-b08d29a5-b2fa-4c85-9772-f5c6e708a1e6.config
/github/runner_temp/git-credentials-b08d29a5-b2fa-4c85-9772-f5c6e708a1e6.config
Removing credentials config '/home/runner/work/_temp/git-credentials-b08d29a5-b2fa-4c85-9772-f5c6e708a1e6.config'
build_pages: 15 pages, 85 assets -> _pages
##[error]Get Pages site failed. Please verify that the repository has Pages enabled and configured to build using GitHub Actions, or consider exploring the `enablement` parameter for this action. Error: API rate limit e…
```

</details>

### tests (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/kajisho5/ffmpeg-skill/actions/runs/46229598662 — dark (conclusion: `cancelled`), 2026-11-29 05:32 UTC
- Dark since: 2026-11-28 12:25 UTC (first run of the current streak)
- Job / step: `test (debian-trixie container, py3.13, ffmpeg 7.1 apt, 2/3)` → `Run python3 tests/run_parallel.py --part 2/3`
- Likely cause: Canceling since a higher priority waiting request for tests-refs/heads/main exists

<details><summary>End of the job log</summary>

```
Ran 92 tests in 297.917s
OK
===== test_asr: OK in 135s (OK) =====
Ran 77 tests in 134.420s
OK
===== test_editing[1/2]: OK in 1288s () =====
OK (skipped=1)
##[error]The operation was canceled.
```

</details>

### release (`.github/workflows/release.yml`)

- Latest run on `main`: https://github.com/kajisho5/ffmpeg-skill/actions/runs/46233783632 — dark (conclusion: `failure`), 2026-11-29 06:30 UTC
- Dark since: 2026-11-29 06:30 UTC (first run of the current streak)
- Job / step: `release` → `Resolve the next version from merged PR labels`
- Likely cause: raise CalledProcessError(retcode, process.args,

<details><summary>End of the job log</summary>

```
        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
        capture_output=True, text=True, check=True).stdout
        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/usr/lib/python3.14/subprocess.py", line 578, in run
    raise CalledProcessError(retcode, process.args,
                             output=stdout, stderr=stderr)
subprocess.CalledProcessError: Command '['gh', 'api', 'repos/kajisho5/ffmpeg-skill/pulls/772', '--jq', '[.labels[].name]']' returned non-zero exit status 1.
##[error]Process completed with exit code 1.
```

</details>

### release-drafter (`.github/workflows/release-drafter.yml`)

- Latest run on `main`: https://github.com/kajisho5/ffmpeg-skill/actions/runs/46233783620 — dark (conclusion: `failure`), 2026-11-29 06:30 UTC
- Dark since: 2026-11-29 06:30 UTC (first run of the current streak)
- Job / step: `update_release_draft` → `Run release-drafter/release-drafter@d1a19e60e81a7e650d00a7de9277f87e439117ea`
- Likely cause: API rate limit exceeded for installation. If you reach out to GitHub Support for help, please include the request ID E400:72549:16F1D65:4861ED6:6B0BC69E and timestamp 2026-11-29 06:30:54 UTC. For more on scraping GitHub and how it may affec

<details><summary>End of the job log</summary>

```
Config fetched from "kajisho5/ffmpeg-skill/.github/release-drafter.yml@main".
##[warning]Use of deprecated 'categories[*].label' or 'categories[*].labels' field detected on category "Fixes". Please migrate. This field will be removed in a future release. To migrate, move the labels into the categ…
##[warning]Use of deprecated 'categories[*].label' or 'categories[*].labels' field detected on category "Features". Please migrate. This field will be removed in a future release. To migrate, move the labels into the ca…
##[warning]Use of deprecated 'exclude-labels' or 'exclude-paths' field detected. Please migrate. This field will be removed in a future release. To migrate, add the correspoding labels or paths to a 'type: "pre-exclude"…
##[warning]Use of deprecated 'version-resolver.major.labels' field detected. Please migrate. This field will be removed in a future release. To migrate, either add 'semver-increment: "major"' to a pre-existing 'type: ch…
##[warning]Use of deprecated 'version-resolver.minor.labels' field detected. Please migrate. This field will be removed in a future release. To migrate, either add 'semver-increment: "minor"' to a pre-existing 'type: ch…
##[warning]Use of deprecated 'version-resolver.patch.labels' field detected. Please migrate. This field will be removed in a future release. To migrate, either add 'semver-increment: "patch"' to a pre-existing 'type: ch…
##[error]API rate limit exceeded for installation. If you reach out to GitHub Support for help, please include the request ID E400:72549:16F1D65:4861ED6:6B0BC69E and timestamp 2026-11-29 06:30:54 UTC. For more on scrapi…
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining ffmpeg-skill!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
