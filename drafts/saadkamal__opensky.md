<!-- dark-draft: saadkamal/opensky -->
<!-- draft-state: ready -->
# Upstream issue draft: saadkamal/opensky

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/saadkamal/opensky/issues/new
- **Stars:** 10148 · **Generated:** 2027-01-01T00:52:52.184Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow failing on main since 2026-12-30
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-12-30. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/saadkamal/opensky/actions/runs/52864639755 — dark (conclusion: `failure`), 2026-12-30 23:45 UTC
- Dark since: 2026-12-30 23:45 UTC (first run of the current streak)
- Job / step: `Desktop · macos-latest` → `Check dependency tree, advisories and registry signatures`
- Likely cause: npm audit fix --force

<details><summary>End of the job log</summary>

```
node_modules/@electron/asar/node_modules/glob
  @electron/asar  >=4.0.0
  Depends on vulnerable versions of glob
  node_modules/@electron/asar
2 moderate severity vulnerabilities
To address all issues (including breaking changes), run:
  npm audit fix --force
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining opensky!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
