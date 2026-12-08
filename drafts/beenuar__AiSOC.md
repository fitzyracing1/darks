<!-- dark-draft: beenuar/AiSOC -->
<!-- draft-state: ready -->
# Upstream issue draft: beenuar/AiSOC

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/beenuar/AiSOC/issues/new
- **Stars:** 9771 · **Generated:** 2026-12-08T18:40:28.576Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Live agent eval (local model)" workflow failing on main since 2026-12-08
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Live agent eval (local model)** workflow (`.github/workflows/live-agent-eval.yml`) on `main` has been failing since 2026-12-08. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/beenuar/AiSOC/actions/runs/48073791032 — dark (conclusion: `failure`), 2026-12-08 13:46 UTC
- Dark since: 2026-12-08 13:46 UTC (first run of the current streak)
- Job / step: `Dispatch the real agent (qwen2.5:0.5b)` → `Append a substrate row to the public scoreboard`
- Likely cause: error: failed to push some refs to 'https://github.com/beenuar/AiSOC'

<details><summary>End of the job log</summary>

```
 ! [rejected]        scoreboard/2026-12-08 -> scoreboard/2026-12-08 (fetch first)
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
