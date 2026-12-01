<!-- dark-draft: mdiri-ai/SoduWork -->
<!-- draft-state: ready -->
# Upstream issue draft: mdiri-ai/SoduWork

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/mdiri-ai/SoduWork/issues/new
- **Stars:** 9467 · **Generated:** 2026-12-01T18:49:02.622Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Source secret scan" workflow failing on main since 2026-12-01
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Source secret scan** workflow (`.github/workflows/security.yml`) on `main` has been failing since 2026-12-01. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/mdiri-ai/SoduWork/actions/runs/46600184546 — dark (conclusion: `failure`), 2026-12-01 07:39 UTC
- Dark since: 2026-12-01 05:36 UTC (first run of the current streak)
- Job / step: `source-secrets` → `Reject high-risk runtime dependency advisories`
- Likely cause: "staleExceptions": [],

<details><summary>End of the job log</summary>

```
minimatch has potential denial of service via globparts amplification - https://github.com/advisories/GHSA-g3hv-75wg-m249
fix available via `npm audit fix --force`
Will install @earendil-works/pi-coding-agent@1.7.0, which is outside the stated dependency range
node_modules/minimatch
4 vulnerabilities (1 moderate, 3 critical)
To address all issues, run:
  npm audit fix --force
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining SoduWork!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
