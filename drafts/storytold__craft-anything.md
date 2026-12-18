<!-- dark-draft: storytold/craft-anything -->
<!-- draft-state: ready -->
# Upstream issue draft: storytold/craft-anything

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/storytold/craft-anything/issues/new
- **Stars:** 53814 · **Generated:** 2026-12-18T12:38:32.097Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow getting cancelled on main since 2026-12-17
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been getting cancelled since 2026-12-17. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/storytold/craft-anything/actions/runs/50077065839 — dark (conclusion: `cancelled`), 2026-12-17 14:33 UTC
- Dark since: 2026-12-17 14:25 UTC (first run of the current streak)
- Job / step: `gate / main CI turn` → `Wait for the turn`
- Likely cause: Canceling since a higher priority waiting request for main-ci-turn-CI-refs/heads/main-["ubuntu-24.04"]- exists

<details><summary>End of the job log</summary>

```
✅ Checksum verification passed. checksum=804116410d1a061f68de628c1554aeb5033aa1fb39d8458bc8c14bc4db9d75de
[command]/usr/bin/tar xz --warning=no-unknown-keyword --overwrite -C /home/runner/work/_temp/087d77b1-b78f-4b1d-84d9-464e5b314554 -f /home/runner/work/_temp/6351e4e4-e720-4948-9ee1-de32a74323d1
Initialized
[harden-runner] main-step
View security insights and recommended policy at:
https://app.stepsecurity.io/github/storytold/craft-anything/actions/runs/50077065839
##[start-action display=Wait for the turn;id=turn.turn]
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining craft-anything!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
