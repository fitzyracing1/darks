<!-- dark-draft: prisma/prisma-cli -->
<!-- draft-state: ready -->
# Upstream issue draft: prisma/prisma-cli

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/prisma/prisma-cli/issues/new
- **Stars:** 26 · **Generated:** 2026-12-17T06:42:03.659Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Publish to npm" workflow failing on main since 2026-12-17
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Publish to npm** workflow (`.github/workflows/publish.yml`) on `main` has been failing since 2026-12-17. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/prisma/prisma-cli/actions/runs/49992378913 — dark (conclusion: `failure`), 2026-12-17 06:29 UTC
- Dark since: 2026-12-17 06:29 UTC (first run of the current streak)
- Job / step: `Publish the release` → `Check the release`
- Likely cause: command (/home/runner/work/prisma-cli/prisma-cli/packages/cli) /home/runner/setup-pnpm/node_modules/.bin/bin/pnpm run conformance exited (1)

<details><summary>End of the job log</summary>

```
ℹ 14 files, total: 844.89 kB
✔ Build complete in 1237ms
wrote 60 result schemas to /home/runner/work/prisma-cli/prisma-cli/packages/prisma/dist/cli
@prisma/cli:conformance
cache bypass, force executing ad27751eef1f6a2e
$ tsx scripts/conformance.ts
conformance: publishing as a release
##[error]command (/home/runner/work/prisma-cli/prisma-cli/packages/cli) /home/runner/setup-pnpm/node_modules/.bin/bin/pnpm run conformance exited (1)
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining prisma-cli!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
