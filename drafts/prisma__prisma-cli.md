<!-- dark-draft: prisma/prisma-cli -->
<!-- draft-state: ready -->
# Upstream issue draft: prisma/prisma-cli

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/prisma/prisma-cli/issues/new
- **Stars:** 26 · **Generated:** 2026-12-11T18:40:52.476Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Publish to npm" workflow failing on main since 2026-11-27
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Publish to npm** workflow (`.github/workflows/publish.yml`) on `main` has been failing since 2026-11-27. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/prisma/prisma-cli/actions/runs/48792372296 — dark (conclusion: `failure`), 2026-12-11 13:28 UTC
- Dark since: 2026-11-27 08:09 UTC (first run of the current streak)
- Job / step: `Publish the dev build` → `Stamp the dev version`
- Likely cause: This error happened while installing a direct dependency of /home/runner/work/prisma-cli/prisma-cli/packages/cli

<details><summary>End of the job log</summary>

```
[ERR_PNPM_NO_MATCHING_VERSION] No matching version found for @prisma/composer-prisma-cloud@0.43.0-dev.1 while fetching it from https://registry.npmjs.org/
This error happened while installing a direct dependency of /home/runner/work/prisma-cli/prisma-cli/packages/cli
The latest release of @prisma/composer-prisma-cloud is "0.43.0".
Other releases are:
  * dev: 0.42.0-dev.4
  * next: 0.43.0
If you need the full list of all 304 published versions run "pnpm view @prisma/composer-prisma-cloud versions".
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining prisma-cli!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
