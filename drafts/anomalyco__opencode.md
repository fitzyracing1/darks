<!-- dark-draft: anomalyco/opencode -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/opencode

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/opencode/issues/new
- **Stars:** 232917 · **Generated:** 2026-12-14T07:03:35.058Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: "release" workflow getting cancelled on dev since 2026-12-14
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **release** workflow (`.github/workflows/release.yml`) on `dev` has been getting cancelled since 2026-12-14. Here is what I saw, in case it's useful:

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/49187758251 — dark (conclusion: `cancelled`), 2026-12-14 00:51 UTC
- Dark since: 2026-12-14 00:51 UTC (first run of the current streak)
- Job / step: `sign-macos` → `Download`
- Likely cause: The run was canceled by @Hona.

<details><summary>End of the job log</summary>

```
Found 19 artifact(s)
Filtering artifacts by pattern 'build-npm'
Preparing to download the following artifacts:
- build-npm (ID: 16707497175, Size: 2192133953, Expected Digest: sha256:bc26aedb944fadbc68ca34d4a6187de7d8be57cf62a14842f5ba1d3ea8dadd87)
Redirecting to blob download url: https://productionresultssa0.blob.core.windows.net/actions-results/4abd14ab-68d7-868f-a213-4c455fe8a122/workflow-job-run-67c53a5d-3556-5f9e-89dc-e2de4a0931b4/artifacts/944d75149a3d10865…
Starting download of artifact to: /Users/runner/work/_temp/in/build-npm
(node:1291) [DEP0005] DeprecationWarning: Buffer() is deprecated due to security and usability issues. Please use the Buffer.alloc(), Buffer.allocUnsafe(), or Buffer.from() methods instead.
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining opencode!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
