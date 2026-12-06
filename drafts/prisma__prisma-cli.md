<!-- dark-draft: prisma/prisma-cli -->
<!-- draft-state: ready -->
# Upstream issue draft: prisma/prisma-cli

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/prisma/prisma-cli/issues/new
- **Stars:** 26 · **Generated:** 2026-12-06T06:43:27.750Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Publish to npm" workflow failing on main since 2026-11-27
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Publish to npm** workflow (`.github/workflows/publish.yml`) on `main` has been failing since 2026-11-27. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/prisma/prisma-cli/actions/runs/47303038216 — dark (conclusion: `failure`), 2026-12-04 09:03 UTC
- Dark since: 2026-11-27 08:09 UTC (first run of the current streak)
- Job / step: `Publish the dev build` → `Check the dev version`
- Likely cause: command (/home/runner/work/prisma-cli/prisma-cli/packages/cli) /home/runner/setup-pnpm/node_modules/.bin/bin/pnpm run conformance exited (1)

<details><summary>End of the job log</summary>

```
  ✔ bumps the minor for `minor`, zeroing the patch — the pre-1.0 breaking bump (1.654166ms)
  ✔ bumps the patch for `patch` — the pre-1.0 compatible bump (0.213719ms)
  ✔ accepts an explicit version that moves forward (0.218248ms)
  ✔ refuses an explicit version that goes backward or nowhere — npm versions are immutable (0.833816ms)
  ✔ refuses anything that is not patch, minor, or an exact X.Y.Z (0.329565ms)
  ✔ refuses a current version that is not an exact X.Y.Z — the engine's line has no pre-releases (0.328533ms)
✔ computeNextEngineVersion (5.558462ms)
##[error]The check could not run: Error: boom
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining prisma-cli!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
