<!-- dark-draft: prisma/prisma-cli -->
<!-- draft-state: ready -->
# Upstream issue draft: prisma/prisma-cli

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/prisma/prisma-cli/issues/new
- **Stars:** 26 · **Generated:** 2026-12-16T00:52:06.672Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Publish to npm" workflow failing on main since 2026-11-27
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Publish to npm** workflow (`.github/workflows/publish.yml`) on `main` has been failing since 2026-11-27. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/prisma/prisma-cli/actions/runs/49546401552 — dark (conclusion: `failure`), 2026-12-15 13:03 UTC
- Dark since: 2026-11-27 08:09 UTC (first run of the current streak)
- Job / step: `Publish the dev build` → `Build the dev version`
- Likely cause: at makeError (file:///home/runner/setup-pnpm/node_modules/.bin/store/v11/links/@/pnpm/11.6.0/be2bc59493046ab8e871eb124fa90d667ef7fc7bb68fb7ba307d11080f832b9d/node_modules/pnpm/dist/pnpm.mjs:36360:21)

<details><summary>End of the job log</summary>

```
    at spawnSubprocessSync (file:///home/runner/setup-pnpm/node_modules/.bin/store/v11/links/@/pnpm/11.6.0/be2bc59493046ab8e871eb124fa90d667ef7fc7bb68fb7ba307d11080f832b9d/node_modules/pnpm/dist/pnpm.mjs:38164:14)
    at execaCoreSync (file:///home/runner/setup-pnpm/node_modules/.bin/store/v11/links/@/pnpm/11.6.0/be2bc59493046ab8e871eb124fa90d667ef7fc7bb68fb7ba307d11080f832b9d/node_modules/pnpm/dist/pnpm.mjs:38094:23)
    at callBoundExeca (file:///home/runner/setup-pnpm/node_modules/.bin/store/v11/links/@/pnpm/11.6.0/be2bc59493046ab8e871eb124fa90d667ef7fc7bb68fb7ba307d11080f832b9d/node_modules/pnpm/dist/pnpm.mjs:40622:23)
    at boundExeca (file:///home/runner/setup-pnpm/node_modules/.bin/store/v11/links/@/pnpm/11.6.0/be2bc59493046ab8e871eb124fa90d667ef7fc7bb68fb7ba307d11080f832b9d/node_modules/pnpm/dist/pnpm.mjs:40599:49)
    at sync (file:///home/runner/setup-pnpm/node_modules/.bin/store/v11/links/@/pnpm/11.6.0/be2bc59493046ab8e871eb124fa90d667ef7fc7bb68fb7ba307d11080f832b9d/node_modules/pnpm/dist/pnpm.mjs:40758:10)
    at runPnpmCli (file:///home/runner/setup-pnpm/node_modules/.bin/store/v11/links/@/pnpm/11.6.0/be2bc59493046ab8e871eb124fa90d667ef7fc7bb68fb7ba307d11080f832b9d/node_modules/pnpm/dist/pnpm.mjs:244491:5)
    at runDepsStatusCheck (file:///home/runner/setup-pnpm/node_modules/.bin/store/v11/links/@/pnpm/11.6.0/be2bc59493046ab8e871eb124fa90d667ef7fc7bb68fb7ba307d11080f832b9d/node_modules/pnpm/dist/pnpm.mjs:246225:7)
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining prisma-cli!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
