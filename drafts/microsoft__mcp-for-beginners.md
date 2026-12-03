<!-- dark-draft: microsoft/mcp-for-beginners -->
<!-- draft-state: ready -->
# Upstream issue draft: microsoft/mcp-for-beginners

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/microsoft/mcp-for-beginners/issues/new
- **Stars:** 17798 · **Generated:** 2026-12-03T12:53:43.056Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: "Sample validation" workflow getting cancelled on main since 2026-12-03
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Sample validation** workflow (`.github/workflows/samples-ci.yml`) on `main` has been getting cancelled since 2026-12-03. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/microsoft/mcp-for-beginners/actions/runs/47081360758 — dark (conclusion: `cancelled`), 2026-12-03 09:58 UTC
- Dark since: 2026-12-03 06:37 UTC (first run of the current streak)
- Job / step: `select` → `Run actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1`
- Likely cause: Canceling since a higher priority waiting request for samples-Sample validation-refs/heads/main exists

<details><summary>End of the job log</summary>

```
hint: Names commonly chosen instead of 'master' are 'main', 'trunk' and
hint: 'development'. The just-created branch can be renamed via this command:
hint:
hint: 	git branch -m <name>
hint:
hint: Disable this message with "git config set advice.defaultBranchName false"
Initialized empty Git repository in /home/runner/work/mcp-for-beginners/mcp-for-beginners/.git/
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining mcp-for-beginners!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
