<!-- dark-draft: Significant-Gravitas/AutoGPT -->
<!-- draft-state: ready -->
# Upstream issue draft: Significant-Gravitas/AutoGPT

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/Significant-Gravitas/AutoGPT/issues/new
- **Stars:** 188330 · **Generated:** 2026-12-07T12:45:08.988Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Security - Public advisory sync" workflow failing on master since 2026-12-07
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Security - Public advisory sync** workflow (`.github/workflows/security-advisory-sync.yml`) on `master` has been failing since 2026-12-07. Here is what I saw, in case it's useful:

- Latest run on `master`: https://github.com/Significant-Gravitas/AutoGPT/actions/runs/47821289726 — dark (conclusion: `failure`), 2026-12-07 12:33 UTC
- Dark since: 2026-12-07 12:33 UTC (first run of the current streak)
- Job / step: `public-data` → `Preview public release-note sections without writing`
- Likely cause: Public release sync failed: Public API read failed; no authenticated fallback

<details><summary>End of the job log</summary>

```
/home/runner/work/_temp/git-credentials-ec53c732-444b-4d89-9e98-dc910674355f.config
/home/runner/work/_temp/git-credentials-ec53c732-444b-4d89-9e98-dc910674355f.config
/github/runner_temp/git-credentials-ec53c732-444b-4d89-9e98-dc910674355f.config
/github/runner_temp/git-credentials-ec53c732-444b-4d89-9e98-dc910674355f.config
Removing credentials config '/home/runner/work/_temp/git-credentials-ec53c732-444b-4d89-9e98-dc910674355f.config'
{"added": 62, "removed": 0, "unlinked": [], "updated": 3}
Public release sync failed: Public API read failed; no authenticated fallback
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining AutoGPT!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
