<!-- dark-draft: storytold/photocraft -->
<!-- draft-state: ready -->
# Upstream issue draft: storytold/photocraft

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/storytold/photocraft/issues/new
- **Stars:** 84940 · **Generated:** 2026-12-18T00:47:50.478Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 4 workflows dark on main ("FreeBSD", "Perf (nightly)", "CI", +1 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### FreeBSD (`.github/workflows/freebsd.yml`)

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/49959083217 — dark (conclusion: `failure`), 2026-12-17 02:25 UTC
- Dark since: 2026-12-05 02:26 UTC (first run of the current streak)
- Job / step: `freebsd / FreeBSD 15 x86_64 (build + test)` → `Build and test`
- Likely cause: The action has timed out.

<details><summary>End of the job log</summary>

```
    dialogs::droplet_ok_validation_tests::stop_for_errors_needs_no_log_file
    menus::perspective_crop_menu_states_tests::a_complete_quad_gates_file_and_window_actions_until_cleared
    tools::type_tool::font_picker_first_style_tests::a_style_row_under_the_chevron_still_applies_that_style
    tools::type_tool::font_picker_recent_tests::a_search_hides_the_recent_section
    tools::type_tool::font_picker_recent_tests::picks_by_click_right_click_and_enter_head_the_reopened_list_newest_first
test result: FAILED. 11497 passed; 8 failed; 5 ignored; 0 measured; 0 filtered out; finished in 1837.90s
error: test failed, to rerun pass `-p photocraft-ui-egui --lib`
##[error]Process completed with exit code 101.
```

</details>

### Perf (nightly) (`.github/workflows/perf-nightly.yml`)

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/49967746707 — dark (conclusion: `cancelled`), 2026-12-17 03:27 UTC
- Dark since: 2026-12-05 03:29 UTC (first run of the current streak)
- Job / step: `perf (macOS, Apple GPU)` → `Run benchmarks`
- Likely cause: The job has exceeded the maximum execution time of 2h0m0s

<details><summary>End of the job log</summary>

```
   Compiling photocraft-engine-vector v0.24.6 (/Users/runner/work/photocraft/photocraft/crates/engine-vector)
   Compiling photocraft-engine v0.24.6 (/Users/runner/work/photocraft/photocraft/crates/engine)
   Compiling memory-stats v1.2.0
   Compiling open v5.4.5
   Compiling egui_kittest v0.37.0 (https://github.com/storytold/egui.git?rev=2bb73d8a200c75634e547460124e6ed1b280547f#2bb73d8a)
   Compiling photocraft-testkit v0.24.6 (/Users/runner/work/photocraft/photocraft/crates/testkit)
   Compiling wat v1.263.0
##[error]The operation was canceled.
```

</details>

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/50041868384 — dark (conclusion: `failure`), 2026-12-17 11:25 UTC
- Dark since: 2026-12-16 11:46 UTC (first run of the current streak)
- Job / step: `gate / lint (artcraft-k8s-main)` → `Gate`
- Likely cause: ModuleNotFoundError: No module named 'yaml'

<details><summary>End of the job log</summary>

```
----------------------------------------------------------------------
Ran 28 tests in 0.149s
OK
Traceback (most recent call last):
  File "/home/runner/_work/photocraft/photocraft/scripts/test-ci-draft-fast-path.py", line 13, in <module>
    import yaml
ModuleNotFoundError: No module named 'yaml'
##[error]Process completed with exit code 1.
```

</details>

### PhotoCraft unsigned nightly (`.github/workflows/nightly.yml`)

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/49980372433 — dark (conclusion: `failure`), 2026-12-17 05:02 UTC
- Dark since: 2026-12-17 05:02 UTC (first run of the current streak)
- Job / step: `unsigned / build-macos` → `Prepare exact original-run identity without editing source`
- Likely cause: release-ref nightly refused: current triggering actor is not approved for manual runs or re-runs; never overwrite/delete/retry an existing tag or release

<details><summary>End of the job log</summary>

```
[command]/opt/homebrew/bin/git config --local --unset includeif.gitdir:/github/workspace/.nightly-tools/.git.path \/github\/runner_temp\/git\-credentials\-29237edc\-8e09\-4f6b\-8645\-2f37fb50afd5\.config
[command]/opt/homebrew/bin/git config --local --get-all includeif.gitdir:/github/workspace/.nightly-tools/.git/worktrees/*.path
/github/runner_temp/git-credentials-29237edc-8e09-4f6b-8645-2f37fb50afd5.config
[command]/opt/homebrew/bin/git config --local --unset includeif.gitdir:/github/workspace/.nightly-tools/.git/worktrees/*.path \/github\/runner_temp\/git\-credentials\-29237edc\-8e09\-4f6b\-8645\-2f37fb50afd5\.config
[command]/opt/homebrew/bin/git submodule foreach --recursive git config --local --show-origin --name-only --get-regexp remote.origin.url
Removing credentials config '/Users/runner/work/_temp/git-credentials-29237edc-8e09-4f6b-8645-2f37fb50afd5.config'
release-ref nightly refused: current triggering actor is not approved for manual runs or re-runs; never overwrite/delete/retry an existing tag or release
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining photocraft!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
