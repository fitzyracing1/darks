<!-- dark-draft: stablyai/orca -->
<!-- draft-state: ready -->
# Upstream issue draft: stablyai/orca

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/stablyai/orca/issues/new
- **Stars:** 166101 · **Generated:** 2026-12-08T18:40:28.576Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Sweep idle branch caches" workflow failing on main since 2026-12-06
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Sweep idle branch caches** workflow (`.github/workflows/ci-branch-cache-sweep.yml`) on `main` has been failing since 2026-12-06. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/stablyai/orca/actions/runs/48130859242 — dark (conclusion: `failure`), 2026-12-08 18:29 UTC
- Dark since: 2026-12-06 12:30 UTC (first run of the current streak)
- Job / step: `sweep` → `Run actions/github-script@v8`
- Likely cause: Actions cache usage 8.10 GB exceeds the 7 GB budget

<details><summary>End of the job log</summary>

```
Deleting superseded setup-java-Linux-x64-gradle-65cfcd79b8c3c1c84cdee8c14fc8c5c85c95b03529ece28f2be02131ec9fe8c7 (844897470 B, idle 9 h)
Deleting superseded signpath-signed-pe-v1-47997916043-1 (64106039 B, idle 8 h)
Deleting superseded orcad-qualified-template-v2-node-github-hosted-4e1fc5dc26642af782ade6e1a38d195b191a9fa7-3d582436f57ff9164be601ba0c3edfde3a7732af-20261208 (46803845 B, idle 8 h)
Deleting superseded orcad-qualified-template-v2-node-github-hosted-4e1fc5dc26642af782ade6e1a38d195b191a9fa7-b6a24704a9b6c1449045e8c37a91cd07b0c4f848-20261208 (43528753 B, idle 8 h)
Removed 43 superseded main caches (1.85 GB)
Removed 0 closed PR caches (0.00 GB)
Cache usage after sweep: 8.10 GB
##[error]Actions cache usage 8.10 GB exceeds the 7 GB budget
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining orca!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
