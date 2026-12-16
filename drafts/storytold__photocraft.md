<!-- dark-draft: storytold/photocraft -->
<!-- draft-state: ready -->
# Upstream issue draft: storytold/photocraft

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/storytold/photocraft/issues/new
- **Stars:** 84670 · **Generated:** 2026-12-16T00:52:06.672Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("FreeBSD", "Perf (nightly)", "CI")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### FreeBSD (`.github/workflows/freebsd.yml`)

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/49447624966 — dark (conclusion: `failure`), 2026-12-15 02:32 UTC
- Dark since: 2026-12-05 02:26 UTC (first run of the current streak)
- Job / step: `freebsd / FreeBSD 15 x86_64 (build + test)` → `Build and test`
- Likely cause: The action has timed out.

<details><summary>End of the job log</summary>

```
  left: {"": true, "edit.assignProfile": true, "edit.autoAlignLayers": false, "edit.autoBlendLayers": false, "edit.checkSpelling": true, "edit.clear": true, "edit.colorSettings": true, "edit.contentAwareFill": false, "e…
 right: {"": true, "edit.assignProfile": true, "edit.autoAlignLayers": false, "edit.autoBlendLayers": false, "edit.checkSpelling": true, "edit.clear": true, "edit.colorSettings": true, "edit.contentAwareFill": false, "e…
failures:
    dialogs::file_ui::custom_paper_tests::custom_paper_ui_edits_reach_preview_and_pdf_and_restore_when_reopened
    menus::perspective_crop_menu_states_tests::a_complete_quad_gates_file_and_window_actions_until_cleared
test result: FAILED. 10103 passed; 2 failed; 5 ignored; 0 measured; 0 filtered out; finished in 2003.72s
error: test failed, to rerun pass `-p photocraft-ui-egui --lib`
##[error]Process completed with exit code 101.
```

</details>

### Perf (nightly) (`.github/workflows/perf-nightly.yml`)

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/49456168302 — dark (conclusion: `cancelled`), 2026-12-15 03:35 UTC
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

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/49685230776 — dark (conclusion: `cancelled`), 2026-12-16 00:38 UTC
- Dark since: 2026-12-16 00:31 UTC (first run of the current streak)
- Job / step: `turn / main CI turn` → `Wait for the turn`
- Likely cause: Canceling since a higher priority waiting request for main-ci-jobs-turn-CI-refs/heads/main- exists

<details><summary>End of the job log</summary>

```
✅ Checksum verification passed. checksum=804116410d1a061f68de628c1554aeb5033aa1fb39d8458bc8c14bc4db9d75de
[command]/usr/bin/tar xz --warning=no-unknown-keyword --overwrite -C /home/runner/work/_temp/b127d03d-9ea7-4a16-a61e-a5d896e5c1f7 -f /home/runner/work/_temp/40083897-6560-4b92-85b7-32a9176c0a97
Initialized
[harden-runner] main-step
View security insights and recommended policy at:
https://app.stepsecurity.io/github/storytold/photocraft/actions/runs/49685230776
##[start-action display=Wait for the turn;id=turn.turn]
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining photocraft!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
