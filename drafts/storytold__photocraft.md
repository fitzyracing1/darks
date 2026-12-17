<!-- dark-draft: storytold/photocraft -->
<!-- draft-state: ready -->
# Upstream issue draft: storytold/photocraft

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/storytold/photocraft/issues/new
- **Stars:** 84889 · **Generated:** 2026-12-17T12:38:58.365Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 5 workflows dark on main ("FreeBSD", "Perf (nightly)", "CI", +2 more)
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

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/49710128337 — dark (conclusion: `cancelled`), 2026-12-16 03:27 UTC
- Dark since: 2026-12-05 03:29 UTC (first run of the current streak)
- Job / step: `perf (macOS, Apple GPU)` → `Run benchmarks`
- Likely cause: The job has exceeded the maximum execution time of 2h0m0s

<details><summary>End of the job log</summary>

```
   Compiling photocraft-gpu v0.24.6 (/Users/runner/work/photocraft/photocraft/crates/gpu)
   Compiling kittest v0.5.0
   Compiling memory-stats v1.2.0
   Compiling open v5.4.5
   Compiling egui_kittest v0.37.0 (https://github.com/storytold/egui.git?rev=dab3e05b3ee4636814834c5d846e12ebcf133dc6#dab3e05b)
   Compiling photocraft-testkit v0.24.6 (/Users/runner/work/photocraft/photocraft/crates/testkit)
   Compiling wat v1.263.0
##[error]The operation was canceled.
```

</details>

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/50041498683 — dark (conclusion: `cancelled`), 2026-12-17 11:23 UTC
- Dark since: 2026-12-16 11:46 UTC (first run of the current streak)
- Job / step: `turn / main CI turn` → `Wait for the turn`
- Likely cause: Canceling since a higher priority waiting request for main-ci-jobs-turn-CI-refs/heads/main- exists

<details><summary>End of the job log</summary>

```
✅ Checksum verification passed. checksum=804116410d1a061f68de628c1554aeb5033aa1fb39d8458bc8c14bc4db9d75de
[command]/usr/bin/tar xz --warning=no-unknown-keyword --overwrite -C /home/runner/work/_temp/9c552688-6d4f-4b92-897c-6015ac0d112a -f /home/runner/work/_temp/e776a07b-f0b1-49c2-a543-31f5f6e11603
Initialized
[harden-runner] main-step
View security insights and recommended policy at:
https://app.stepsecurity.io/github/storytold/photocraft/actions/runs/50041498683
##[start-action display=Wait for the turn;id=turn.turn]
##[error]The operation was canceled.
```

</details>

### SonarCloud (`.github/workflows/sonarcloud.yml`)

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/50034928246 — dark (conclusion: `failure`), 2026-12-17 10:46 UTC
- Dark since: 2026-12-16 23:01 UTC (first run of the current streak)
- Job / step: `sonarcloud / SonarCloud Scan` → `Fail on Rust shard test failures`
- Likely cause: Coverage shard 4 tests failed (exit 100)

<details><summary>End of the job log</summary>

```
12:16:46.418 INFO  ------------- Upload SCA dependency files
12:16:48.485 INFO  Successfully sent architecture data
12:16:50.582 INFO  Sensor cache published successfully
12:16:53.840 INFO  Analysis total time: 5:00.553 min
12:16:53.841 INFO  SonarScanner Engine completed successfully
12:16:54.027 INFO  EXECUTION SUCCESS
12:16:54.028 INFO  Total time: 5:06.204s
##[error]Coverage shard 4 tests failed (exit 100)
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
