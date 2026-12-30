<!-- dark-draft: beenuar/AiSOC -->
<!-- draft-state: ready -->
# Upstream issue draft: beenuar/AiSOC

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/beenuar/AiSOC/issues/new
- **Stars:** 9898 · **Generated:** 2026-12-30T00:49:43.865Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("Grading integrity", "Live agent eval (local model)")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Grading integrity (`.github/workflows/grading-integrity.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52623194910 — dark (conclusion: `failure`), 2026-12-29 22:01 UTC
- Dark since: 2026-12-28 14:43 UTC (first run of the current streak)
- Job / step: `No run on main ended cancelled` → `Ask the Actions API what actually ran`
- Likely cause: the cancellation is correct, record it in that gate's EXCEPTIONS with the

<details><summary>End of the job log</summary>

```
Find out why it was cancelled. If a concurrency group did it,
scripts/check_workflow_concurrency.py explains the shape and the fix. If
the cancellation is correct, record it in that gate's EXCEPTIONS with the
reason and what is lost.
Re-run it rather than excusing it, and do so now: the window above is the
whole of what this gate can see, so once the run ages out of it this
report goes green with nothing fixed.
##[error]Process completed with exit code 1.
```

</details>

### Live agent eval (local model) (`.github/workflows/live-agent-eval.yml`)

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/52498605682 — dark (conclusion: `failure`), 2026-12-29 10:13 UTC
- Dark since: 2026-12-29 10:13 UTC (first run of the current streak)
- Job / step: `Dispatch the real agent (qwen2.5:0.5b)` → `Append a substrate row to the public scoreboard`
- Likely cause: error: failed to push some refs to 'https://github.com/beenuar/AiSOC'

<details><summary>End of the job log</summary>

```
 ! [rejected]          scoreboard/2026-12-29 -> scoreboard/2026-12-29 (fetch first)
error: failed to push some refs to 'https://github.com/beenuar/AiSOC'
hint: Updates were rejected because the remote contains work that you do not
hint: have locally. This is usually caused by another repository pushing to
hint: the same ref. If you want to integrate the remote changes, use
hint: 'git pull' before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining AiSOC!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
