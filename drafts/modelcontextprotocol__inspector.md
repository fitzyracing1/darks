<!-- dark-draft: modelcontextprotocol/inspector -->
<!-- draft-state: ready -->
# Upstream issue draft: modelcontextprotocol/inspector

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/modelcontextprotocol/inspector/issues/new
- **Stars:** 11525 · **Generated:** 2026-12-20T12:37:03.294Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "SDK Watch" workflow failing on main since 2026-12-17
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **SDK Watch** workflow (`.github/workflows/sdk-watch.yml`) on `main` has been failing since 2026-12-17. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/modelcontextprotocol/inspector/actions/runs/50587413579 — dark (conclusion: `failure`), 2026-12-20 05:43 UTC
- Dark since: 2026-12-17 05:43 UTC (first run of the current streak)
- Job / step: `post (3337, MCP TypeScript SDK, modelcontextprotocol/typescript-sdk, 2.5.0, 2.6.0)` → `Post the analysis to the issue`
- Likely cause: failed to run git: fatal: not a git repository (or any of the parent directories): .git

<details><summary>End of the job log</summary>

```
(node:1981) [DEP0005] DeprecationWarning: Buffer() is deprecated due to security and usability issues. Please use the Buffer.alloc(), Buffer.allocUnsafe(), or Buffer.from() methods instead.
(Use `node --trace-deprecation ...` to show where the warning was created)
SHA256 digest of downloaded artifact is a32f22ce4081dfe228aa02079cff854f878154634ae724fd716151f3ec7afb3d
Artifact download completed successfully.
Total of 1 artifact(s) downloaded
Download artifact has finished successfully
failed to run git: fatal: not a git repository (or any of the parent directories): .git
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining inspector!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
