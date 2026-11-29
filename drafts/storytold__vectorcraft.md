<!-- dark-draft: storytold/vectorcraft -->
<!-- draft-state: ready -->
# Upstream issue draft: storytold/vectorcraft

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/storytold/vectorcraft/issues/new
- **Stars:** 12184 · **Generated:** 2026-11-29T06:44:09.141Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("SonarCloud", "Release")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### SonarCloud (`.github/workflows/sonarcloud.yml`)

- Latest run on `main`: https://github.com/storytold/vectorcraft/actions/runs/46232815231 — dark (conclusion: `cancelled`), 2026-11-29 06:17 UTC
- Dark since: 2026-11-27 22:28 UTC (first run of the current streak)
- Likely cause: run cancelled

### Release (`.github/workflows/release.yml`)

- Latest run on `main`: https://github.com/storytold/vectorcraft/actions/runs/46217841670 — dark (conclusion: `failure`), 2026-11-29 02:53 UTC
- Dark since: 2026-11-29 02:53 UTC (first run of the current streak)
- Job / step: `credits / refresh` → `Refresh contributor credits for this release commit`
- Likely cause: Not Found

<details><summary>End of the job log</summary>

```
/home/runner/work/_temp/git-credentials-3dff6665-1a44-4e1a-845d-feee46af12a9.config
/github/runner_temp/git-credentials-3dff6665-1a44-4e1a-845d-feee46af12a9.config
/github/runner_temp/git-credentials-3dff6665-1a44-4e1a-845d-feee46af12a9.config
Removing credentials config '/home/runner/work/_temp/git-credentials-3dff6665-1a44-4e1a-845d-feee46af12a9.config'
##[start-action display=Generate and validate contributor credits;id=__self.__run]
Contributor refresh failed: gh failed: gh: Not Found
Not Found
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining vectorcraft!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
