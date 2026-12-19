<!-- dark-draft: anomalyco/opencode -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/opencode

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/opencode/issues/new
- **Stars:** 234245 · **Generated:** 2026-12-19T00:47:18.152Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "release" workflow failing on dev since 2026-12-19
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **release** workflow (`.github/workflows/release.yml`) on `dev` has been failing since 2026-12-19. Here is what I saw, in case it's useful:

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/50419123673 — dark (conclusion: `failure`), 2026-12-19 00:35 UTC
- Dark since: 2026-12-19 00:35 UTC (first run of the current streak)
- Job / step: `plan-engines` → `Check out release scripts and engine versions`
- Likely cause: The process '/usr/bin/git' failed with exit code 128

<details><summary>End of the job log</summary>

```
hint: 	git branch -m <name>
hint:
hint: Disable this message with "git config set advice.defaultBranchName false"
Initialized empty Git repository in /home/runner/work/opencode/opencode/.git/
From https://github.com/anomalyco/opencode
 * branch            fca395d7db14cfa149e7ebf491ee60bc8026e0f9 -> FETCH_HEAD
.git/info/sparse-checkout
##[error]fatal: unable to access 'https://github.com/anomalyco/opencode/': SSL connection timeout
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining opencode!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
