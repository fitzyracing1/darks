<!-- dark-draft: tiann/iDroid -->
<!-- draft-state: ready -->
# Upstream issue draft: tiann/iDroid

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/tiann/iDroid/issues/new
- **Stars:** 18947 · **Generated:** 2026-12-23T00:49:30.775Z
- Nothing in this file has been sent anywhere.

## Skipped: upstream already tracking

- Issues (`.github/workflows/issues.yml`): [issue #913](https://github.com/tiann/iDroid/issues/913) "Issues", [issue #3729](https://github.com/tiann/iDroid/issues/3729) "performance issues", [issue #1594](https://github.com/tiann/iDroid/issues/1594) "S24fe issues", [issue #2444](https://github.com/tiann/iDroid/issues/2444) "Graphical Issues and Artifacts", [issue #1641](https://github.com/tiann/iDroid/issues/1641) "Audio and Video Decoding Issues"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: "PR Review" workflow failing on main since 2026-12-22
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **PR Review** workflow (`.github/workflows/pr-review.yml`) on `main` has been failing since 2026-12-22. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/tiann/iDroid/actions/runs/51183513511 — dark (conclusion: `failure`), 2026-12-22 22:13 UTC
- Dark since: 2026-12-22 22:13 UTC (first run of the current streak)
- Job / step: `pr-review (3512)` → `Analyze requirement, approach, and code`
- Likely cause: reject(new Error('${program2} exited with code ${code}'));

<details><summary>End of the job log</summary>

```
                 ^
Error: codex exited with code 1
    at ChildProcess.<anonymous> (/home/runner/work/_actions/openai/codex-action/v1.11/dist/main.js:23546:18)
    at ChildProcess.emit (node:events:514:28)
    at maybeClose (node:internal/child_process:1172:16)
    at ChildProcess._handle.onexit (node:internal/child_process:335:5)
Node.js v24.24.0
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining iDroid!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
